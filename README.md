# Binance Transaction Streaming

**Event-driven ingestion | Python · Apache Kafka · WebSocket · Docker**

A local streaming ingestion prototype that converts public BTC/USDT trade events into transaction-shaped messages, publishes them to Kafka and lands them as newline-delimited JSON for downstream analytics.

## Architecture

```mermaid
flowchart LR
 A[Binance US WebSocket] --> B[Python producer]
 B --> C[Kafka transactions topic]
 C --> D[Python consumer]
 D --> E[Append-only JSONL]
 E --> F[Optional pandas CSV export]
 E -.-> G[Downstream batch ingestion]
```

## Event contract

| Field | Meaning |
|---|---|
| txn_id | Source trade identifier |
| amount | Trade price multiplied by quantity |
| user_id | Random synthetic identifier |
| location | Random synthetic country |
| merchant_id | Hash-derived synthetic identifier |
| timestamp | Producer UTC processing time |

These are market trades enriched with simulated attributes, not actual customer payment transactions or verified fraud labels.

## Quick start

Prerequisites: Docker Compose, Python, Jupyter and network access to Binance US.

```bash
docker compose up -d
pip install kafka-python websocket-client pandas jupyter
jupyter notebook
```

Run [KafkaProducer.ipynb](KafkaProducer.ipynb) and [consumer.ipynb](consumer.ipynb) in separate kernels. The producer connects to localhost:9092; the consumer appends to output_transactions.json. Stop the consumer before running its optional CSV conversion cell. Stop the producer and use docker compose down when finished.

## Engineering trade-offs

The producer flushes each event and uses acks=1; the consumer flushes each line. This favors a simple demonstration over throughput. The consumer group and earliest offset policy do not guarantee exactly-once persistence. Reconnect logic is recursive and Python hash values may vary across processes.

## Verification and roadmap

Confirm messages reach the transactions topic and that output lines parse independently. Test restart, duplicate delivery and disconnect behavior before relying on the pipeline. No throughput or latency benchmark has been verified.

Spark Structured Streaming, durable cloud storage, deduplication and fraud detection are future work, not current features.

Related project: [Unified Data Onboarding](https://github.com/divin-di/unified-data-onboarding).
