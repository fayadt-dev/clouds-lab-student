# Phase 6 — Review of PR #12 (an agent's Terraform)

## The three faults

**Fault A**

<!--answer:fault_a_where-->
google_cloud_run_v2_service.chat, scaling block, min_instance_count = 1 (line 125)
<!--/answer-->

<!--answer:fault_a_what-->
SPEC asks the service to scale to zero. min_instance_count = 1 keeps one instance (1 vCPU, 1 GiB) running 24/7, so it is billed all the time, even with no traffic. The comment "keep one warm" hides a monthly cost and breaks the free-tier rule.
<!--/answer-->

<!--answer:fault_a_fix-->
    scaling {
      min_instance_count = 0
      max_instance_count = 3
    }
<!--/answer-->

**Fault B**

<!--answer:fault_b_where-->
google_project_iam_member.chat_roles, "roles/bigquery.dataViewer" in the for_each set (line 69)
<!--/answer-->

<!--answer:fault_b_what-->
SPEC asks for a least-privilege custom role with only bigquery.tables.get and bigquery.tables.getData. dataViewer lets the chat service read every table in every dataset of the project. If the service were compromised, all project data would be exposed.
<!--/answer-->

<!--answer:fault_b_fix-->
resource "google_project_iam_member" "chat_roles" {
  for_each = toset([
    "roles/bigquery.jobUser",
    "roles/datastore.user",
  ])
  project = var.project
  role    = each.key
  member  = "serviceAccount:${google_service_account.chat.email}"
}

resource "google_project_iam_custom_role" "chat_bq_reader" {
  role_id     = "${replace(var.service_name, "-", "")}BigQueryReader"
  title       = "Chat BigQuery Reader"
  permissions = ["bigquery.tables.get", "bigquery.tables.getData"]
}

resource "google_project_iam_member" "chat_custom_role" {
  project = var.project
  role    = google_project_iam_custom_role.chat_bq_reader.name
  member  = "serviceAccount:${google_service_account.chat.email}"
}
<!--/answer-->

**Fault C**

<!--answer:fault_c_where-->
google_logging_project_sink.requests_to_bq: missing unique_writer_identity = true and no IAM binding on the logs dataset (line 196)
<!--/answer-->

<!--answer:fault_c_what-->
The sink is created without error, but it has no identity allowed to write to the eurecomgpt_logs dataset. Logging cannot deliver the request logs, so the dataset stays empty. Apply succeeds and nothing warns you; you only see it when you try to query the logs.
<!--/answer-->
<!--answer:fault_c_fix-->
resource "google_logging_project_sink" "requests_to_bq" {
  name                   = "${var.service_name}-requests-to-bq"
  destination            = "bigquery.googleapis.com/projects/${var.project}/datasets/${google_bigquery_dataset.logs.dataset_id}"
  filter                 = "resource.type = \"cloud_run_revision\" AND resource.labels.service_name = \"${var.service_name}\" AND log_name = \"projects/${var.project}/logs/run.googleapis.com%2Frequests\""
  unique_writer_identity = true
  bigquery_options {
    use_partitioned_tables = true
  }
}

resource "google_bigquery_dataset_iam_member" "sink_writer" {
  dataset_id = google_bigquery_dataset.logs.dataset_id
  role       = "roles/bigquery.dataEditor"
  member     = google_logging_project_sink.requests_to_bq.writer_identity
}
<!--/answer-->

## Verdict

<!--answer:verdict-->
After the three fixes I would approve it. Fault C is the hardest to notice after apply: everything looks green and the service works; you only discover it when the logs dataset is empty, like in my Task 6 (bq ls would show no requests table), or by an error in the sink's writer logs. Fault A shows up on the bill, fault B only in an IAM audit.
<!--/answer-->