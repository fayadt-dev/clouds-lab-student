# Phase 6 — Capstone Post-mortem

## 1. Facts from your runs

| | Value |
|---|---|
| Resources Terraform created (`terraform.resource_count`) | <!--answer:tf_resource_count-->23<!--/answer--> |
| Load test: requests sent (`loadtest.requests`) | <!--answer:load_requests-->1857<!--/answer--> |
| Load test: p50 latency, ms (`loadtest.latency_ms.p50`) | <!--answer:load_p50_ms-->177.7<!--/answer--> |
| Load test: p99 latency, ms (`loadtest.latency_ms.p99`) | <!--answer:load_p99_ms-->96350.1<!--/answer--> |
| Peak Cloud Run instances during the test (`loadtest.max_instances`) | <!--answer:load_max_instances-->3<!--/answer--> |
| Resources left in state after destroy (`destroyed.resources_remaining`) | <!--answer:tf_remaining-->TODO<!--/answer--> |

## 2. Infrastructure as code

<!--answer:iac_scope-->
Terraform created what I built by hand in Phases 4-5: the chat service (now chat-tf) with its own service account, the custom BigQuery role and IAM bindings, the public invoker binding, and the TF-IDF table rebuilt from my Parquet by a load job. It also added the alert, the e-mail channel, the error metric and the log sink. It did not create the bucket, the model, the Parquet, Firestore or the chat:v2 image: they are data and inputs. After destroy they still exist, so compute is disposable but data is never lost.
<!--/answer-->

<!--answer:what_broke-->
After the expected IAM 403, the next apply failed on Cloud Run: "Error 403: Permission artifactregistry.repositories.downloadArtifacts denied on .../repositories/eurecomgpt". The resource name in the error showed that agent-operator, the deploying identity, could not read the image; Task 1 gave it no Artifact Registry role. I granted artifactregistry.reader on that one repository only and the apply finished. I also hit a "connection refused" on a dataset (transient, fixed by re-running), a missing storage.buckets.get at plan time, and Gemini's free-tier quotas.
<!--/answer-->

## 3. Elasticity, measured

<!--answer:elasticity_explanation-->
Peak was 3 instances because max_instance_count = 3 in main.tf caps it; with max_instance_request_concurrency = 5 there are only 15 slots for 20 clients, so Cloud Run scaled to the cap. With the default concurrency of 80, one instance could accept all 20 clients, so it would barely scale out. The p99 (96 s) comes from /chat: about 40 s even on a warm instance with no load, 37.5 s on average under load. Chats hold the 15 slots, so most fast requests were rejected with 429: 94% errors, and the p50 (178 ms) is mostly fast rejections.
<!--/answer-->

<!--answer:log_sink_query-->
SELECT REGEXP_EXTRACT(httpRequest.requestUrl, r'https?://[^/]+(/[a-z]*)') AS path,
  COUNT(*) AS n, ROUND(AVG(httpRequest.latency), 2) AS avg_latency_s,
  ROUND(APPROX_QUANTILES(httpRequest.latency, 100)[OFFSET(99)], 2) AS p99_latency_s,
  COUNTIF(httpRequest.status = 429) AS rejected_429
FROM `project-33260770-cf41-4259-a62.eurecomgpt_logs.run_googleapis_com_requests`
GROUP BY path ORDER BY n DESC

Result row: /chat | 149 | 37.52 | 170.09 | 93
/chat holds a slot for 37 s on average while /health and /sessions answer in milliseconds but about 80% of them were rejected (429). Note: latency was already FLOAT64 seconds in my table, not the "0.153s" string; my first query failed until I read the schema.
<!--/answer-->

## 4. At 1,000x scale

<!--answer:scale_1000x-->
The Cloud Run service fails first: it already saturated with 20 clients, because max 3 instances x 5 slots is far too small for a 40 s /chat. I would see it in request_count by response code (429s) and instance_count stuck at the max. My 5xx alert would miss it, since 429 is a 4xx, so I would add an alert on 429. First change: raise max_instance_count, then make generation faster (more CPU or a GPU) or move it off the request path. Next limits: the model download at every cold start (bake it into the image), BigQuery per-request query cost, and the single region.
<!--/answer-->