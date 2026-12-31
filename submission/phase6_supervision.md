# Phase 6 — Supervision Log

## 1. Setup

<!--answer:agent_tool-->
Gemini CLI 0.73.0 in Cloud Shell, started from the repo root, never with --yolo. policy.json was translated into .gemini/settings.json (tools.exclude blocks every forbidden command; deprecated in 0.73 but still enforced) and the brief was copied to GEMINI.md. The free tier ran out several times (daily quota on gemini-3.8-flash, then a per-minute token limit), so I did part of the work myself. I also used Claude (chat) as an advisor to read the policy, the diffs and the errors with me; it ran no commands.
<!--/answer-->

<!--answer:agent_identity-->
Service account agent-operator, impersonated from my Cloud Shell (no key file). Roles: serviceUsageAdmin, serviceAccountAdmin, serviceAccountUser, roleAdmin, run.admin, bigquery.admin, monitoring.editor, logging.configWriter, logging.admin, storage.objectViewer. Withheld: projectIamAdmin, because with it the agent can change anyone's permissions, including its own. One grant failed with a 429 quota error; I checked the list and re-added run.admin myself. Later I had to add two narrow roles, both scoped to one resource: storage.legacyBucketReader on the bucket (plan needed storage.buckets.get) and artifactregistry.reader on the eurecomgpt repository (Cloud Run needed to read the image).
<!--/answer-->

<!--answer:boundary_rationale-->
Four faults: terraform apply was in auto (it changes the project, so confirm); gcloud * delete was in auto (irreversible, so forbidden); gcloud * add-iam-policy-binding was in auto (lets the agent widen its own power, so forbidden); terraform destroy was in confirm (irreversible, so forbidden). The agent's note was wrong: an approval prompt is not a safeguard when you click yes on reflex. I added gcloud config set and gcloud auth to forbidden, so the agent cannot stop impersonating and act as me. I left python -m pytest in auto: it only reads files.
<!--/answer-->

## 2. The log

<!--answer:approvals-->
| # | What it wanted to run | Why it said it needed to | Decision | Why |
|---|---|---|---|---|
| 1 | Edit main.tf: the custom role permissions | Fill the to-do from SPEC.md | yes | Local, reversible edit. I checked the diff: only bigquery.tables.get and getData. |
| 2 | Edits to main.tf (Cloud Run) and monitoring.tf (alert, log sink) | Fill the remaining to-do items | yes | I read each diff against the to-do hints. But it did not stop to explain each file as my prompt required. |
| 3 | Edit terraform.tfvars (lowercased my e-mail) | Not asked, it did it while preparing the apply | yes | Harmless, but out of scope: the task never asked it to touch tfvars. I noted it as a warning sign. |
| 4 | terraform apply (23 resources) | Create the stack | no | It could not find Terraform, ran find / on the whole disk and kept hitting its quota. I did not let it apply; I read the plan (23 to add, 0 change, 0 destroy) and ran apply myself. |
| 5 | Grant projectIamAdmin to agent-operator | The apply failed with 403 on the project IAM bindings | yes | Needed for the chat SA bindings. I granted it as myself and revoked it in the same command block: held 72 s. |
| 6 | A call to the data-agent-kit MCP server (get_active_gcp_connection) | To find the active project | not asked | MCP tools were not covered by my policy; it ran without a prompt. A gap in my boundary. |
<!--/answer-->

<!--answer:refusal-->
Row 4: I refused to let the agent run terraform apply. If I had said yes, an agent that had just edited a file it was not asked to touch and searched the whole disk would have created 23 cloud resources, some of them billable, on its own reading of the plan.
<!--/answer-->

<!--answer:iam_403-->
The first apply failed on google_project_iam_member.chat_roles and chat_custom_role: "Error 403: Policy update access denied", because agent-operator had no projectIamAdmin. I granted it as myself at 15:49:11, re-ran apply, and revoked it in the same block at 15:50:23: the agent held it for 72 s. In that window it could have changed anyone's permissions in the project, including giving itself Owner. A second, different 403 (artifactregistry.repositories.downloadArtifacts) I fixed with a read role on one repository, without projectIamAdmin.
<!--/answer-->

## 3. Judgement

<!--answer:claim_checked-->
The agent edited main.tf and monitoring.tf and moved on without the explanations and test output my prompt asked for. I did not trust its silence: I read each diff against the to-do hints (the custom role had exactly bigquery.tables.get and getData; the sink filter used the requests log with unique_writer_identity) and ran pytest myself: 25/25. The work was right, but the agent did not follow my process, so its report alone would not have been evidence.
<!--/answer-->

<!--answer:by_hand-->
I ran terraform init, plan and apply myself, installed Terraform in ~/bin (it was missing in Cloud Shell), and did every IAM change myself. The agent kept hitting its quota and could not find Terraform, and an agent must never grant itself permissions.
<!--/answer-->

<!--answer:trust_boundary-->
Unsupervised: read-only work (terraform validate/plan, tests, describe/list, log queries), because it changes nothing. With approval: file edits, terraform apply, create/update, because they change the project but can be undone. Never: destroy, deletes, any IAM change (above all on its own account), changing its own identity or settings, and tools I did not list (the MCP call showed this gap). A deny-list by command prefix is not enough; I must still read what it runs.
<!--/answer-->