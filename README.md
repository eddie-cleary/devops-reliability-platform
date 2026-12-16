# DevOps Reliability Platform

A containerized FastAPI service deployed to AWS ECS through an automated CI/CD pipeline. The project demonstrates infrastructure as code, automated testing, container deployment, rollback, health monitoring, and outage alerting.

## Overview

The project has two parts:

- **Service:** a FastAPI app with endpoints that simulate healthy, failing, slow, and flaky behavior.
- **Monitor:** a Python script that checks the service's health endpoint on an interval and records the status and latency of each check.

Both run as separate containers in one ECS task on an EC2 instance. The infrastructure is defined in Terraform. An Application Load Balancer (ALB) serves as the public entry point, forwards requests to the FastAPI service, and performs health checks against `/healthy`.

## Architecture

[![System architecture](docs/images/architecture.svg)](docs/images/architecture.svg)

*Click the diagram to view it at full size.*

## CI/CD Pipeline

- **Pull requests:** Run Python tests and validate Terraform formatting and configuration for both bootstrap and runtime infrastructure.
- **Build and push:** Merges to `main` trigger Docker image builds. Images are tagged with the commit SHA and pushed to Amazon ECR.
- **Deployment:** GitHub Actions registers a new ECS task definition revision, updates the ECS service, and waits for deployment stability.
- **Automatic rollback:** The ECS deployment circuit breaker restores the last successful deployment if the new deployment fails.
- **Smoke testing:** After deployment, GitHub Actions requests `/healthy` through the ALB and verifies the HTTP status and response body. A failed smoke test does not trigger rollback.
- **Authentication:** GitHub Actions authenticates to AWS using OIDC without storing long-lived AWS credentials.
- **Branch protection:** Changes to `main` require a pull request and a passing `tests` check.

## Monitoring and Alerting

- **Application monitoring:** A Python monitor periodically checks the FastAPI health endpoint and records response status and latency in SQLite.
- **Centralized logging:** Both containers send logs to Amazon CloudWatch Logs.
- **Infrastructure monitoring:** A CloudWatch alarm monitors the ECS service's `RunningTaskCount` metric and enters ALARM when the running task count drops below one.
- **Notifications:** Amazon SNS sends email notifications when the alarm enters ALARM or returns to OK.

## Evidence/Reproduction

| Scenario | Expected and observed outcome | Evidence |
|---|---|---|
| Successful deployment | Images built, pushed, and deployed to ECS | [Workflow](https://github.com/eddie-cleary/devops-reliability-platform/actions/runs/38459962322) · [Screenshot](docs/images/ecs-deployment.png) |
| Failed deployment | ECS automatically restored the previous working revision | [Workflow](https://github.com/eddie-cleary/devops-reliability-platform/actions/runs/38602956975) · [Screenshot](docs/images/ecs-rollback.png) |
| Successful smoke test | Health endpoint returned the expected status and response body | [Workflow](https://github.com/eddie-cleary/devops-reliability-platform/actions/runs/39294723616) · [Screenshot](docs/images/smoke-test-pass.png) |
| Failed smoke test | An intentionally incorrect response body was detected | [Workflow](https://github.com/eddie-cleary/devops-reliability-platform/actions/runs/39299865959) · [Screenshot](docs/images/smoke-test-fail.png) |
| Simulated outage | Scaling ECS to zero triggered a CloudWatch alarm and SNS email notification | [Runbook](docs/runbook.md) |
| Service recovery | Restoring the desired task count returned the alarm to OK and triggered a recovery email | [Runbook](docs/runbook.md) |

> **Environment availability:** The development infrastructure is torn down when idle to minimize AWS costs. Deployment jobs may fail while the environment is offline.


## Technology Stack

| Category | Technologies |
|---|---|
| Application | Python, FastAPI |
| Monitoring | Python, SQLite, CloudWatch, SNS |
| Containerization | Docker, Amazon ECR |
| Compute | Amazon ECS, EC2 |
| Networking | VPC, Application Load Balancer |
| Infrastructure as Code | Terraform |
| CI/CD | GitHub Actions |
| Testing | pytest, HTTP smoke tests |
| Authentication | AWS IAM, OIDC |

## Local setup and tests

Requires Git and Python 3.14. AWS credentials are not required for local testing.

```bash
git clone https://github.com/eddie-cleary/devops-reliability-platform.git
cd devops-reliability-platform

python3.14 -m venv .venv
source .venv/bin/activate

python -m pip install -r requirements-dev.txt
python -m pip check
python -m pytest -v tests
```

The tests cover health classification, SQLite storage, API responses, and the monitor checking a local HTTP service. Two integration tests briefly start local servers on ports 8001 and 8002.

## Run locally

From the repository root, start the API in one terminal:

```bash
source .venv/bin/activate
python -m uvicorn service.app:app --host 127.0.0.1 --port 8000
```

In a second terminal, also from the repository root:

```bash
source .venv/bin/activate

curl http://127.0.0.1:8000/healthy

python -m monitor.monitor \
  --url http://127.0.0.1:8000/healthy \
  --interval 10
```

The API should return `{"status":"ok"}`. The monitor checks it every ten seconds, prints the health result, and saves check history to a local SQLite file named `checks.db`.

To exercise failure detection, stop the monitor and rerun it with the URL ending in `/error`. The monitor should report `UNHEALTHY`.

## AWS operations

See the [operations runbook](docs/runbook.md) for starting, verifying, testing, troubleshooting, and shutting down the AWS environment.
