# Resume - Base
# Style: see Resume_Style.md (Catppuccin Mocha/Latte split, Inconsolata)

---

# Otis Stamp
**Principal Platform Engineer**
Gainesville, FL | 786.280.9932 | otistamp@gmail.com
https://github.com/otistamp

---

## SUMMARY

Principal platform engineer who owns the AWS, Kubernetes, infrastructure-as-code and CI/CD foundation an engineering org ships on. A decade-plus of backend and data engineering means the platform is built around how application teams actually work.

---

## STRENGTHS

- Platform Engineering & Developer Experience
- Kubernetes & AWS Infrastructure
- Infrastructure as Code (Terraform / OpenTofu)
- CI/CD & Release Engineering
- Observability & Reliability
- Distributed Backend & Data Systems

---

## TECHNOLOGY SUMMARY

**Languages:** Python, JavaScript, TypeScript, BASH, HTML, CSS, Rust, Java
**Datastores:** MySQL, Postgres, Elasticsearch, MongoDB, Redis / Valkey, Athena, Hadoop
**Infrastructure:** Kubernetes (EKS), Karpenter, KEDA, Helm, Argo CD, Terraform, OpenTofu, Docker, GitHub Actions (self-hosted ARC)
**Messaging / Queues:** Kafka, AWS EventBridge, SQS, RabbitMQ, Redis
**Observability:** Prometheus, Grafana, Loki, Fluent Bit, CloudWatch, Sentry

---

## EXPERIENCE

### Feathr - Gainesville, FL / Remote
**Principal Platform Engineer** | May 2025 - Present

Principal engineer on the platform team, owning AWS, EKS, infrastructure-as-code and CI/CD for the engineering org.

- Designed and built the org's self-service infrastructure-as-code platform (OpenTofu): shared modules and plan-on-PR / apply-on-merge pipelines across every environment, with Cloudflare and the GitHub org also managed as code
- Brought hand-built production infrastructure under code and hardened access with GitHub OIDC instead of static keys, a least-privilege plan role, per-workload IAM, and secrets kept out of state
- Rolled out Karpenter on EKS in stages and built a dedicated node pool for self-hosted GitHub Actions runners (ARC), scaling to a 32-runner pool
- Made deploys of stateful services safer with versioned database and search migrations, production dry runs on pull requests, gradual worker rollouts, disruption budgets and queue-based autoscaling
- Expanded observability with kube-prometheus-stack and Fluent Bit to Loki log shipping, and hardened the Argo CD GitOps install
- Built a shared AI code review service on Amazon Bedrock, running on the org's own runners and adopted across repositories
- Previously on the integrations pod: built the CRM integrations platform (Salesforce, Blackbaud, Virtuous) and the donation event ingestion pipeline

### Trajector - Gainesville, FL / Remote
**Senior Software Engineer** | February 2022 - October 2024

- Designed and introduced event-driven architecture across multiple products using AWS EventBridge and SQS, enabling reliable async propagation of state changes between decoupled services
- Automated AWS and Azure infrastructure-as-code deployment using Terraform, reducing provisioning time and environment drift
- Built and maintained GitHub Actions CI/CD pipelines covering test, build, and deploy stages
- Deployed and operated containerized services on Kubernetes via custom Helm charts
- Built backend infrastructure and async task pipeline for an AI/ML system that parsed veteran questionnaire data, matched responses against qualifying benefits criteria, and generated statements and claims

### Feathr - Gainesville, FL / Remote
**Senior Software Engineer** | May 2018 - February 2022

- Designed and implemented a high-throughput asynchronous job and worker queue in Python (SQS, MongoDB), replacing a synchronous processing bottleneck and enabling reliable at-scale task execution with retry and failure handling
- Built a Redis-backed caching layer between the application and Elasticsearch, significantly reducing query load and improving response times for high-traffic endpoints
- Led migration of the entire backend codebase from Python 2.7 to 3.8, updating dependencies and ensuring zero-downtime continuity
- Dockerized a monolithic application into independently deployable containers, improving service isolation, observability, and deployment reliability

### Peerfit - Remote
**Lead Backend Engineer** | July 2016 - April 2018

- Designed and maintained a RESTful API using Django REST Framework powering a consumer-facing web application
- Migrated backend infrastructure from AWS EC2 instances to Docker containers deployed in a GCP Kubernetes cluster, improving scalability and operational consistency
- Introduced CI via GitLab, establishing automated test gates across the engineering team

### Stonevault - Gainesville, FL
**Software Engineer** | August 2015 - July 2016

- Built subscription billing and merchant payment processing for a CPA platform (AngularJS, Django)

### Grooveshark - Gainesville, FL
**Data Engineer** | January 2012 - May 2015

- Designed and implemented the royalty reporting system, aggregating streaming data to generate accurate per-label and per-artist payouts
- Migrated 8,000 subscribed users between payment processors with zero data loss
- Built robust ETL pipelines processing millions of stream events per day, supporting licensing compliance and business analytics

---

## PROJECTS & OPEN SOURCE

- [glitchwing](https://github.com/otistamp/glitchwing) - pure-Rust flight cockpit for WiFi-camera toy drones: live video, gamepad control and a neon HUD on Android
- [PostHog Terraform provider](https://github.com/PostHog/terraform-provider-posthog/pull/159) - added the anonymize_ips project setting (Go, merged)
- [flask-caching](https://github.com/pallets-eco/flask-caching/pull/638) - fixed memoize/cached under Python 3.14 annotations (merged)

---

## EDUCATION

**University of Florida** - Gainesville, FL
Computer Engineering, 2006-2009
