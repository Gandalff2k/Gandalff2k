## Hi, I'm Danylo

Backend engineer from Lviv, Ukraine. I work with Python and Go, and I like the parts of a system that break: a bank that doesn't answer, an event that arrives twice, a server that goes down in the middle of a request.

At **Momentum Squads** I work on live client products: payments, Telegram bots, monitoring and security of the servers they run on. I'm also finishing a Software Engineering degree at Lviv Polytechnic.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/danylo-korol-a66076303)

### [PayFlow](https://github.com/Gandalff2k/PayFlow), a payment platform in Go

<a href="https://github.com/Gandalff2k/PayFlow"><img src="assets/payflow.svg" alt="On a decline PayFlow switches to another bank; on a timeout it asks the bank what happened instead of charging again" width="100%"></a>

Eight services that take payments through several banks, keep a double-entry ledger, check fraud and handle disputes. The banks are simulated, the failures are real: I stopped Postgres and Kafka, slowed the banks down and killed replicas under load.

| 200 payments per second, 10 min | Rolling restart under load | Empty AWS account to running |
|:---:|:---:|:---:|
| **0 errors, p99 311 ms** | **0 of 71,970 requests failed** | **6.5 min** |

<details>
<summary><b>What happened when I broke it</b></summary>
<br>

| Fault | Result |
|---|---|
| One bank never answers | Its circuit breaker opens, approval stays at 98.6% |
| Kafka down for 30 s | Payments keep working, the backlog drains after the restart |
| Postgres down for 30 s | Requests fail in 5 ms instead of hanging, recovery without restarts |
| A payments replica killed | The other one finishes its payments |

After every run a checker confirmed that nobody was charged twice and the ledger balanced.
</details>

<details>
<summary><b>How it is deployed</b></summary>
<br>

Terraform makes the server, Ansible installs k3s, Argo CD brings up the rest from git.

<img src="https://raw.githubusercontent.com/Gandalff2k/PayFlow/main/assets/argocd-aws.png" alt="Argo CD on the EC2 server with every application healthy" width="100%">
</details>

### More projects

- [**CarFlow**](https://github.com/Gandalff2k/CarFlowMVP): Peer-to-peer car rental in Python. An early version of my diploma project: Kafka, Debezium, live telemetry over WebSocket
- [**Saga orchestrator**](https://github.com/Gandalff2k/saga-orchestrator3.0): Seat booking in Go that undoes itself when a step fails
- [**CinemaX**](https://github.com/Gandalff2k/cinema_booking): Cinema tickets in FastAPI: live seat map, Stripe payments, QR tickets by email
- [**AutoService**](https://github.com/Gandalff2k/auto_service): Car repair shop in FastAPI and HTMX, from booking to work order

### Tools

**Backend**

![Go, Python, FastAPI, Django, PostgreSQL, Redis, MongoDB, Elasticsearch, Kafka, RabbitMQ](https://skillicons.dev/icons?i=go,py,fastapi,django,postgres,redis,mongodb,elasticsearch,kafka,rabbitmq)

**Infrastructure**

![Docker, Kubernetes, Terraform, Ansible, AWS, GitHub Actions, Prometheus, Grafana, Nginx, Linux](https://skillicons.dev/icons?i=docker,kubernetes,terraform,ansible,aws,githubactions,prometheus,grafana,nginx,linux)
