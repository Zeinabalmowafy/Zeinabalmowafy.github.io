---
title: "Aceleron Cloud Services"
excerpt: "Multi-tier serverless and containerised backend platform powering Aceleron's IoT, operations, and smart energy domains on AWS."
header:
  teaser: /assets/images/projects/aceleron-cloud-services.png
tags:
  - Python
  - AWS Lambda
  - AWS ECS
  - AWS RDS
  - AWS SQS
  - Docker
  - Terraform
  - REST API
  - IoT
order: 1
---

## Overview

Aceleron Cloud Services is a collection of backend services forming the core of Aceleron's cloud platform. The platform is structured around four domains — **Authentication**, **IoT**, **Operations**, and **Aceleron Smart Energy (ASE)** — each served by a layered service architecture designed for scalability, maintainability, and clear separation of concerns.

## Architecture

The platform is split into four distinct service tiers, each with a defined responsibility:

**Macroservices** act as the public-facing API layer, implemented as AWS Lambda functions with shared layers. They handle incoming requests across the four domains and delegate heavy lifting to microservices. They have no direct database access.

**Microservices** are containerised REST APIs running on AWS ECS (Fargate), handling fast and frequent operations with full read/write database access via AWS RDS (PostgreSQL).

**Watchservices** are scheduled services for longer-running or complex batch operations, triggered on a time-driven basis.

**Eventservices** are event-driven services handling notifications and prompts, typically triggered by upstream system events via AWS SQS.

### Production vs Development Environment

| Component | Production | Development |
|---|---|---|
| Public API | AWS API Gateway | SAM Local |
| Macroservice | AWS Lambda | SAM Local + lambci |
| Queue | AWS SQS | Localstack |
| Microservice | AWS ECS | Docker + Flask |
| Database | AWS RDS (PostgreSQL) | Docker + Postgres image |

## Tech Stack

- **Language:** Python 3.8
- **Infrastructure:** Terraform
- **Compute:** AWS Lambda, AWS ECS/Fargate
- **Storage:** AWS RDS (PostgreSQL), AWS S3
- **Messaging:** AWS SQS
- **API:** OpenAPI Specification (OAS) 3.0, AWS API Gateway
- **Containerisation:** Docker, Docker Compose
- **CI/CD:** Pre-commit hooks (isort, black, flake8, prettier, commitizen), conventional commits, automated CHANGELOG generation
- **Testing:** pytest, coverage reporting, mypy type checking

## Key Engineering Decisions

- **Local production parity** — Docker Compose + SAM Local + Localstack reproduces the full production topology locally with hot-reload, minimising environment drift.
- **OAS-first API design** — All endpoints defined in OpenAPI 3.0 and bundled via `swagger-cli` before deployment; Terraform consumes the OAS files directly to provision API Gateway.
- **Conventional commits + Commitizen** — Enforced via pre-commit hooks to enable automated semantic versioning and CHANGELOG generation.
- **Layered Lambda architecture** — Shared Lambda layers reduce cold start size and allow common dependencies to be updated independently of business logic.

## Role & Contributions

As Senior IoT Software Engineer at Aceleron Energy, I designed and maintained the service architecture across all four domains, built and iterated on the IoT macroservice and microservice layers, established the local development environment parity tooling, and led the adoption of pre-commit quality gates and type hinting across the codebase.
