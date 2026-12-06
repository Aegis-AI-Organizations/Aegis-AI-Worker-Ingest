# Ingest Worker Architecture

The Ingest worker is a **Rust Temporal worker** on the fixed `INGEST_TASK_QUEUE`. It is not an agent-facing gRPC server.

## Flow

1. The Brain starts `IngestTopologyWorkflow` after an agent reports `UPLOAD_COMPLETE`, with bucket, key, agent and company as arguments.
2. An activity downloads the topology JSON from MinIO (using the configured `MINIO_BUCKET`).
3. The payload is written to ClickHouse, then to Neo4j (see [the graph](../Brain/neo4j-graph.md)).

## Properties

- Tenant context comes from the workflow arguments supplied by Brain, not from certificate names or incoming gRPC metadata. There is no Redis hot-buffer path; Redis alone is not an implemented dependency of this flow.
- TLS and mTLS settings apply to the worker's **Temporal client** and are disabled by default.
- A separate batching helper uses batches of 1,000 events or 1 second. It is not wired into the main topology workflow.
- Neo4j writes use scoped `MERGE`; ClickHouse inserts can duplicate on retry.
- No throughput figure is claimed: there is no benchmark behind a events-per-second number. Autoscaling with KEDA is declared in the Infra repository and not verified here.
