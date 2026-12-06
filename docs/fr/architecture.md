# Architecture du worker Ingest

Le worker Ingest est un **worker Temporal en Rust** sur la task queue fixe `INGEST_TASK_QUEUE`. Ce n'est pas un serveur gRPC exposé aux agents.

## Flux

1. Brain démarre `IngestTopologyWorkflow` après qu'un agent a signalé `UPLOAD_COMPLETE`, avec bucket, clé, agent et entreprise comme arguments.
2. Une activité télécharge le JSON de topologie depuis MinIO (avec le `MINIO_BUCKET` configuré).
3. Le payload est écrit dans ClickHouse, puis dans Neo4j (voir [le graphe](../Brain/neo4j-graph.md)).

## Propriétés

- Le contexte tenant vient des arguments du workflow fournis par Brain, pas de noms de certificats ni de métadonnées gRPC entrantes. Il n'y a pas de chemin de buffer chaud Redis ; Redis seul n'est pas une dépendance implémentée de ce flux.
- Les réglages TLS et mTLS concernent le **client Temporal** du worker et sont désactivés par défaut.
- Un utilitaire de batch séparé utilise des lots de 1 000 événements ou 1 seconde. Il n'est pas raccordé au workflow principal de topologie.
- Les écritures Neo4j utilisent un `MERGE` cloisonné ; les insertions ClickHouse peuvent être dupliquées lors d'un retry.
- Aucun débit n'est revendiqué : aucun benchmark ne fonde un nombre d'événements par seconde. L'autoscaling KEDA est déclaré dans le dépôt Infra et non vérifié ici.
