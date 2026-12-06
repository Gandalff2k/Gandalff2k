# Danylo Korol

Backend engineer working with Go and Python, based in Lviv, Ukraine.

Most of what I build is about keeping data and money correct when things fail:
event-driven services with outbox and inbox, sagas, idempotency,
and PostgreSQL concurrency - locks, transactions, indexes.

## Projects

**[PayFlow](https://github.com/Gandalff2k/PayFlow)** - payment orchestrator in Go.
Event-sourced payments, card vault, antifraud over gRPC, double-entry ledger,
multi-bank failover, disputes and settlement. Tested under load and chaos:
200 RPS with p99 311 ms, no double charges, ledger always balanced.
Runs on Kubernetes with Helm.

**[CarFlow](https://github.com/Gandalff2k/REPO_MVP)** - peer-to-peer car rental with telematics.
11 services on Kafka with outbox and Debezium, GPS trackers over TCP (Teltonika Codec 8/12),
a detector for speeding and crashes. This is the early MVP; the full version is my
diploma project and stays private until the defense in 2027.

**[Saga orchestrator](https://github.com/Gandalff2k/saga-orchestrator3.0)** - the same
booking saga built three times: Python on RabbitMQ, then Kafka with Debezium,
then Go with my own sharded outbox relay.

## Stack

Go, Python (FastAPI, Django) · PostgreSQL, Redis, MongoDB, Elasticsearch ·
Kafka, RabbitMQ · Docker, Kubernetes, Helm · OpenTelemetry, Prometheus, Grafana

## Contact

[LinkedIn](https://www.linkedin.com/in/danylo-korol-a66076303) · korol.danylo.g@gmail.com
