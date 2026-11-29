# Weather-Alert-API

**Event-driven weather alerts on Kubernetes.** Users set *watches* on a US zip code with rules such as "temperature above 90°F". Three Spring Boot microservices exchange events over Kafka to poll the weather and decide when to alert. The services run on a self-managed Kubernetes cluster on AWS, with CI/CD, autoscaling, metrics and centralized logging.

> Built as a graduate cloud-engineering project at Northeastern University (2021). Organization with the original course repos: [agrawal-nar-Advance-Cloud](https://github.com/agrawal-nar-Advance-Cloud).

## How it works

```
 client ──REST──▶ webapp-backend ──▶ Kafka [watch] ──▶ poller ──every 30s──▶ OpenWeatherMap
                     │ MySQL (RDS)                        │
                     ▼                                    ▼
                  users, watches,                  Kafka [weather] ──▶ notifier ──▶ MySQL (RDS)
                  alert rules                                          (alert decisions)
```

| Service | Responsibility |
| --- | --- |
| [`webapp-backend`](webapp-backend) | REST API for users and watches (`/v1/user`, `/v1/watch`). A watch holds a zip code and alert rules on `temp`, `feels_like`, `temp_min`, `temp_max`, `pressure` or `humidity` with `gt`/`gte`/`lt`/`lte`. Every create, update or delete is published to the `watch` topic. |
| [`poller`](poller) | Keeps the active watches per zip code from the `watch` topic, calls the OpenWeatherMap API for each watched zip code every 30 seconds, and publishes readings to the `weather` topic. |
| [`notifier`](notifier) | Consumes `weather` and evaluates each alert rule. It records `ALERT_SEND`, suppresses repeats (`ALERT_IGNORED_DUPLICATE`), and stops after a threshold (`ALERT_IGNORED_THRESHOLD_REACHED`). |

Each service exposes Prometheus metrics (messages published and consumed per topic, publish latency).

![Architecture](Arc.png)

## Platform

| Area | Implementation |
| --- | --- |
| Cluster | Kubernetes on AWS built with **kops**, provisioned by **Ansible** ([`k8s`](k8s)): cluster, RDS (MySQL), VPC peering |
| Delivery | **Jenkins** server provisioned by Ansible ([`jenkins`](jenkins)). Per-service Jenkinsfiles build Docker images and deploy with **Helm** |
| Scaling | Cluster Autoscaler for nodes, HorizontalPodAutoscaler per service, rolling updates with readiness/liveness probes |
| Traffic | NGINX ingress controller |
| Observability | Prometheus and Grafana (service metrics), EFK stack (Elasticsearch, Fluentd, Kibana) for logs ([`app-prereq-helm-charts`](app-prereq-helm-charts)) |
| Messaging | Kafka, deployed with Helm |

## Running it

Each folder has its own README with details. Order of operations:

1. **Infrastructure:** [`k8s`](k8s) creates the cluster, RDS and VPC peering with Ansible.
2. **CI server:** [`jenkins`](jenkins) sets up Jenkins.
3. **Platform services:** [`app-prereq-helm-charts`](app-prereq-helm-charts) installs Kafka, NGINX, Prometheus, Grafana and EFK.
4. **Applications:** [`webapp-backend`](webapp-backend), [`poller`](poller) and [`notifier`](notifier) are built and deployed by their Jenkins pipelines with Helm.

### Configuration and secrets

No credentials are committed. Provide them at deploy time:

| Setting | Where |
| --- | --- |
| OpenWeatherMap API key | `secret.openweather.apiKey` in the poller's untracked `helm/myvalues.yaml`. It reaches the pod as the `OPENWEATHER_API_KEY` env var from a Kubernetes Secret. |
| Database connection | `RDS_CONNECTION_STRING`, `RDS_DB_NAME`, `RDS_USER_NAME`, `RDS_PASSWORD` env vars |
| Docker registry credentials | `secret.dockercred.dockerconfigjson` in each service's `myvalues.yaml` |

## Tech stack

Java · Spring Boot · Kafka · MySQL (Amazon RDS) · Docker · Kubernetes (kops) · Helm · Jenkins · Ansible · Prometheus · Grafana · EFK · NGINX · AWS

## License

[MIT](LICENSE)
