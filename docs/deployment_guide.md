

# Deployment Guide

**Project:** AI-Powered Database Migration Framework  
**Author:** Sumit Gupta  
**Copyright:** © 2026 Sumit Gupta  
**Version:** 0.1.0  
**Initial Migration Path:** Oracle Database to PostgreSQL

---

## 1. Introduction

This document describes the proposed deployment architecture and procedures for the AI-Powered Database Migration Framework.

The framework is designed to operate in multiple environments:

- Local development.
- Docker-based development.
- Dedicated migration servers.
- Enterprise-controlled environments.
- Cloud-hosted database environments.

The initial prototype consists of Python modules for schema analysis, datatype mapping, SQL translation, metadata extraction, target preparation, and validation.

A complete production deployment requires additional integration, security hardening, and end-to-end testing.

## 2. Deployment Architecture

The proposed deployment architecture separates migration processing from source and target database infrastructure.

```text
                Migration Administrator
                         |
                         v
                  Python Framework
                         |
              +----------+----------+
              |                     |
              v                     v
       Oracle Extractor       AI Integration
              |               (Future Phase)
              v                     |
        Oracle Database             |
              |                     |
              +----------+----------+
                         |
                         v
                Migration Engine
                         |
                         v
                 PostgreSQL Loader
                         |
                         v
                 PostgreSQL Target
                         |
                         v
                 Validation Engine
                         |
                         v
                  Audit Reports
```

## 3. Deployment Requirements

### 3.1 Application Requirements

| Component | Requirement |
|---|---|
| Python | 3.10 or higher |
| Database driver | python-oracledb |
| PostgreSQL driver | psycopg |
| Testing | pytest |
| Version control | Git |
| Container platform | Docker (optional) |

### 3.2 Infrastructure Requirements

Recommended development infrastructure:

| Resource | Recommendation |
|---|---|
| CPU | 4 cores |
| Memory | 8–16 GB |
| Disk | 10 GB or more |
| Network | Secure connectivity to both databases |
| Operating system | Linux, Windows, or macOS |

Actual production sizing must be based on migration volume, concurrency, database size, and workload characteristics.

## 4. Deployment Model 1: Local Development

Local deployment is suitable for development and component testing.

### Step 1: Clone the Repository

```bash
git clone https://github.com/sumitmasters2007/ai-powered-database-migration-framework.git

cd ai-powered-database-migration-framework
```

### Step 2: Create Virtual Environment

```bash
python -m venv venv
```

Activate the environment.

Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Linux/macOS:

```bash
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
python -m pip install --upgrade pip

pip install -r requirements.txt
```

### Step 4: Configure Database Connections

Set the Oracle and PostgreSQL environment variables according to:

`docs/installation_and_configuration.md`

### Step 5: Execute the Prototype

Run the Oracle metadata extractor:

```bash
python migration/oracle_extractor.py
```

Run unit tests:

```bash
python -m pytest tests/ -v
```

## 5. Deployment Model 2: Docker-Based Environment

Docker provides a consistent environment for application development and integration testing.

### 5.1 Proposed Container Architecture

```text
             Docker Environment
                     |
          +----------+----------+
          |                     |
          v                     v
    Migration App          PostgreSQL
          |
          |
          v
    Oracle Database
    (External or Separate Container)
```

Oracle connectivity may use an externally managed Oracle database or an approved Oracle container image.

### 5.2 Dockerfile

Create a `Dockerfile` in the repository root.

```dockerfile
# Copyright © 2026 Sumit Gupta

FROM python:3.12-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

COPY requirements.txt .

RUN pip install --no-cache-dir --upgrade pip \
    && pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "-m", "pytest", "tests/", "-v"]
```

This Dockerfile provides a development and test image. It is not a production migration service entry point.

### 5.3 Docker Compose

Create `docker-compose.yml`.

```yaml
# Copyright © 2026 Sumit Gupta

services:

  postgres:
    image: postgres:17
    container_name: migration-postgres

    environment:
      POSTGRES_DB: migration_target
      POSTGRES_USER: migration_user
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Set POSTGRES_PASSWORD}

    ports:
      - "5432:5432"

    volumes:
      - postgres_data:/var/lib/postgresql/data

    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U migration_user -d migration_target
      interval: 10s
      timeout: 5s
      retries: 5

  migration-app:
    build:
      context: .

    container_name: migration
