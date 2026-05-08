# gcp-data-platform

Cross-cloud data engineering and ML on Google Cloud Platform — BigQuery analytics, batch and streaming pipelines on Dataflow and Dataproc, AutoML, and a Vertex AI capstone.

I'm an AWS engineer first. This repo exists to show I can work across clouds — translating concepts, knowing the equivalents, and not falling apart when a project requires GCP. It's also where I do most of my data engineering exploration since GCP's analytics stack is genuinely strong.

---

## Architecture

![Architecture](docs/architecture.png)

GCP's data stack maps cleanly: **BigQuery** is the analytics warehouse (Redshift/Snowflake equivalent), **Dataflow** runs Apache Beam pipelines for batch and streaming (Glue/Kinesis Analytics equivalent), **Dataproc** runs managed Spark/Hadoop (EMR equivalent), **Pub/Sub** is the messaging backbone (Kinesis/Kafka equivalent), and **Vertex AI** is the unified ML platform (SageMaker equivalent).

The recurring pattern in this repo: data lands in Cloud Storage or arrives via Pub/Sub, gets transformed by Dataflow or processed by Dataproc, lands in BigQuery for analytics, and feeds Vertex AI for ML.

---

## What's inside

| Folder | Description |
|---|---|
| [`01-bigquery-resource-analytics`](./01-bigquery-resource-analytics) | Analyzing resource usage data with BigQuery — partitioned tables, clustering, materialized views, and cost-aware query patterns. |
| [`02-dataproc-spark-fundamentals`](./02-dataproc-spark-fundamentals) | Running PySpark jobs on Dataproc — cluster sizing, autoscaling policies, and ephemeral cluster patterns. |
| [`03-dataproc-advanced-optimization`](./03-dataproc-advanced-optimization) | Advanced Dataproc optimization and cloud-native Spark processing — Spark on GKE, ephemeral clusters per job, cost vs latency tradeoffs. |
| [`04-dataflow-batch-pipelines`](./04-dataflow-batch-pipelines) | Scalable batch data pipelines using Dataflow and Apache Beam — windowing, side inputs, and the unified batch/stream model. |
| [`05-pubsub-streaming-pipelines`](./05-pubsub-streaming-pipelines) | Real-time streaming pipelines with Pub/Sub, Dataflow, and Cloud Composer for orchestration. End-to-end event ingestion to BigQuery. |
| [`06-automl-tabular`](./06-automl-tabular) | AutoML for tabular data — when AutoML beats hand-built models and when it doesn't. |
| [`07-vertex-ai-ml-pipelines`](./07-vertex-ai-ml-pipelines) | Production ML pipelines on Vertex AI — training jobs, model registry, batch prediction, online endpoints, and migration from notebook-based workflows. |
| [`08-vertex-ai-search-capstone`](./08-vertex-ai-search-capstone) | End-to-end capstone: Vertex AI Search and Conversation, building a knowledge-retrieval app on GCP's GenAI stack. The GCP analog to my AWS Bedrock work. |

---

## Tech stack

- **Storage / Warehouse:** BigQuery, Cloud Storage
- **Processing:** Dataflow (Apache Beam), Dataproc (Spark, Hadoop), Cloud Functions
- **Streaming:** Pub/Sub, Dataflow streaming
- **Orchestration:** Cloud Composer (managed Airflow)
- **ML:** Vertex AI (training, model registry, endpoints), AutoML, Vertex AI Search
- **IAM:** Service accounts, Workload Identity (GKE)
- **Languages:** Python (Beam SDK, PySpark), SQL (Standard SQL on BigQuery)

---

## Key concepts demonstrated

- BigQuery cost optimization — partitioning, clustering, materialized views, querying only the columns you need
- Apache Beam's unified batch/stream model and why it matters for code reuse
- Ephemeral Dataproc clusters per job vs long-running clusters — cost and reliability tradeoffs
- Pub/Sub at-least-once delivery and dedup patterns
- Vertex AI's pipeline construct vs raw training jobs
- The AutoML decision: when "let the platform pick" beats hand-tuning

---

## How to run

```bash
# Easiest starting point — BigQuery is mostly free for small data
cd 01-bigquery-resource-analytics
gcloud auth login
gcloud config set project YOUR_PROJECT_ID
bq query --use_legacy_sql=false < queries/01_partitioned_view.sql
```

> **Cost note:** Dataflow and Dataproc both bill per worker-hour. Vertex AI endpoints bill 24/7 once deployed. BigQuery bills per query (data scanned), so a poorly written query against TB-scale public datasets can be expensive — use `--dry_run` to estimate first.

---

## Lessons learned / production considerations

- **BigQuery's cost model rewards lazy data:** Partitioned + clustered tables that you query with predicate pushdown are nearly free. The same query against a flat table can cost dollars per run. Schema design matters more than query optimization.
- **Apache Beam is more portable than DirectRunner suggests:** Beam pipelines run on Dataflow (GCP), Spark, Flink, and others. In practice, runner-specific quirks bite you — what runs on Dataflow doesn't always run on Spark without rework. Treat Beam's portability as "easier than rewriting" rather than "write once, run anywhere."
- **Dataproc autoscaling is honest about its limits:** It scales workers based on YARN pending memory; it doesn't scale based on Spark stages or skew. For workloads with bursty stages, you sometimes want to over-provision and finish faster.
- **Pub/Sub is at-least-once, plan for duplicates:** Exactly-once is supported in Dataflow but adds latency and cost. For most workloads, design downstream consumers to be idempotent and accept the occasional duplicate.
- **Vertex AI's pipeline DSL has a learning curve:** The Kubeflow Pipelines underneath are powerful but verbose. For teams without ML platform engineers, simpler tools (or just well-orchestrated Cloud Functions) often beat the Vertex AI pipeline learning investment.
- **AutoML rarely beats a well-tuned XGBoost on tabular data:** It does well enough that it's worth trying as a baseline. But for production critical-path models, the explainability and tuning controls of hand-built models usually win.
- **IAM on GCP is more permissive than AWS by default:** Project-level roles like Editor grant a frighteningly broad set of permissions. Always start with predefined roles scoped to specific resources, never project-level admin grants.

---

## Cross-cloud notes

Quick-reference mapping for someone who knows AWS:

| AWS | GCP |
|---|---|
| Redshift | BigQuery |
| Glue | Dataflow (for Beam) / Dataproc (for Spark) |
| Kinesis | Pub/Sub |
| EMR | Dataproc |
| SageMaker | Vertex AI |
| S3 | Cloud Storage |
| DynamoDB | Firestore / Bigtable (depending on access pattern) |
| IAM Roles | Service Accounts |
| EC2 IAM Instance Profile | Workload Identity (on GKE) |
| Lambda | Cloud Functions / Cloud Run |
| Step Functions | Cloud Workflows / Composer (Airflow) |
| Athena | BigQuery (querying GCS) |
| Bedrock | Vertex AI (PaLM/Gemini) |

---

## Cleanup

```bash
# Per-folder
terraform destroy   # where applicable
# Or manually:
gcloud dataflow jobs cancel <job-id>
gcloud dataproc clusters delete <cluster-name>
gcloud ai endpoints delete <endpoint-id> --region=<region>
```

Vertex AI endpoints in particular bill 24/7 — always confirm they're deleted, not just undeployed.

---

## Related

- [aws-data-engineering](https://github.com/akshaychavan/aws-data-engineering) — equivalent patterns on AWS
- [aws-genai-engineering](https://github.com/akshaychavan/aws-genai-engineering) — the AWS counterpart to the Vertex AI Search capstone
