

# Installation and Configuration Guide

**Project:** AI-Powered Database Migration Framework  
**Author:** Sumit Gupta  
**Copyright:** © 2026 Sumit Gupta  
**Version:** 0.1.0

---

## 1. Introduction

This document explains how to install and configure the AI-Powered Database Migration Framework for local development and testing.

The initial prototype focuses on Oracle Database as the source platform and PostgreSQL as the target platform.

The instructions cover:

- Python environment setup.
- Project dependencies.
- Oracle database connectivity.
- PostgreSQL connectivity.
- Environment variables.
- Framework configuration.
- Component execution.
- Testing and troubleshooting.

## 2. System Requirements

### 2.1 Hardware Requirements

Recommended development environment:

| Component | Recommendation |
|---|---|
| Processor | 4 CPU cores or higher |
| Memory | 8 GB minimum; 16 GB recommended |
| Storage | 10 GB available |
| Network | Connectivity to source and target databases |
| Operating system | Windows, Linux, or macOS |

These are development recommendations, not benchmark requirements.

### 2.2 Software Requirements

| Software | Purpose |
|---|---|
| Python 3.10+ | Framework execution |
| Oracle Database | Source database |
| PostgreSQL | Target database |
| SQL Developer | Oracle administration and inspection |
| pgAdmin | PostgreSQL administration |
| Git | Source control |
| Visual Studio Code | Development environment |

Use compatible versions of the Python database drivers and database servers.

## 3. Clone the Repository

Open a terminal and execute:

```bash
git clone https://github.com/sumitmasters2007/ai-powered-database-migration-framework.git

cd ai-powered-database-migration-framework
```

If the repository is private, configure GitHub authentication before cloning.

## 4. Create a Python Virtual Environment

### Windows

```powershell
python -m venv venv

.\venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, use:

```cmd
venv\Scripts\activate.bat
```

### Linux and macOS

```bash
python3 -m venv venv

source venv/bin/activate
```

Verify the Python version:

```bash
python --version
```

## 5. Install Python Dependencies

Install the database connectivity libraries:

```bash
python -m pip install --upgrade pip

pip install oracledb psycopg[binary]
```

Install testing dependencies:

```bash
pip install pytest
```

If using a requirements file, a minimal initial `requirements.txt` can contain:

```text
oracledb
psycopg[binary]
pytest
```

Install:

```bash
pip install -r requirements.txt
```

Additional libraries should be added only when required by implemented components.

## 6. Oracle Database Configuration

### 6.1 Oracle Connectivity

The framework uses the Python Oracle Database driver:

`python-oracledb`

Install:

```bash
pip install oracledb
```

The driver supports Thin mode without a separate Oracle Client installation for supported connection configurations.

Thick mode may be required for certain advanced Oracle client capabilities.

### 6.2 Oracle Environment Variables

Configure the following values.

**Windows PowerShell:**

```powershell
$env:ORACLE_USER="migration_readonly"
$env:ORACLE_PASSWORD="your-secure-password"
$env:ORACLE_DSN="hostname:1521/service_name"
$env:ORACLE_SCHEMA="SOURCE_SCHEMA"
$env:ORACLE_METADATA_OUTPUT="oracle_schema_metadata.json"
```

**Linux and macOS:**

```bash
export ORACLE_USER="migration_readonly"
export ORACLE_PASSWORD="your-secure-password"
export ORACLE_DSN="hostname:1521/service_name"
export ORACLE_SCHEMA="SOURCE_SCHEMA"
export ORACLE_METADATA_OUTPUT="oracle_schema_metadata.json"
```

Replace all example values with the appropriate database connection information.

### 6.3 Oracle Privileges

The Oracle migration account should have the minimum privileges required to access the selected schema metadata and approved source data.

For metadata extraction, access to relevant Oracle `ALL_*` dictionary views is required.

Additional object access may be needed for data extraction.

Do not use an unrestricted DBA account for routine migration extraction.

## 7. PostgreSQL Database Configuration

### 7.1 PostgreSQL Installation

Install PostgreSQL using the official installer or an approved organizational deployment method.

Official documentation:

https://www.postgresql.org/docs/

Verify the PostgreSQL installation:

```bash
psql --version
```

### 7.2 Create the Target Database

Connect to PostgreSQL:

```bash
psql -U postgres
```

Create the target database:

```sql
CREATE DATABASE migration_target;
```

Create a dedicated migration user:

```sql
CREATE USER migration_user
WITH PASSWORD 'your-secure-password';
```

Grant database connectivity:

```sql
GRANT CONNECT ON DATABASE migration_target
TO migration_user;
```

Connect to the target database and configure schema privileges:

```sql
CREATE SCHEMA migration_schema;

GRANT USAGE, CREATE
ON SCHEMA migration_schema
TO migration_user;
```

Additional permissions may be required depending on whether the framework creates tables, loads data, or performs validation.

### 7.3 PostgreSQL Environment Variables

**Windows PowerShell:**

```powershell
$env:POSTGRES_HOST="localhost"
$env:POSTGRES_PORT="5432"
$env:POSTGRES_DB="migration_target"
$env:POSTGRES_USER="migration_user"
$env:POSTGRES_PASSWORD="your-secure-password"
$env:POSTGRES_SCHEMA="migration_schema"
```

**Linux and macOS:**

```bash
export POSTGRES_HOST="localhost"
export POSTGRES_PORT="5432"
export POSTGRES_DB="migration_target"
export POSTGRES_USER="migration_user"
export POSTGRES_PASSWORD="your-secure-password"
export POSTGRES_SCHEMA="migration_schema"
```

## 8. Environment Configuration File

For local development, environment variables can be maintained in a `.env` file if a compatible environment loader is added to the project.

Example `.env.example`:

```text
ORACLE_USER=migration_readonly
ORACLE_PASSWORD=replace_me
ORACLE_DSN=localhost:1521/orclpdb1
ORACLE_SCHEMA=SOURCE_SCHEMA
ORACLE_METADATA_OUTPUT=oracle_schema_metadata.json

POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=migration_target
POSTGRES_USER=migration_user
POSTGRES_PASSWORD=replace_me
POSTGRES_SCHEMA=migration_schema
```

Important:

- Do not commit `.env` files.
- Keep credentials outside source code.
- Use a managed secrets service for production deployments.
- Ensure environment variables are loaded before executing framework components.

## 9. Initial Framework Execution

### 9.1 Oracle Metadata Extraction

Run the Oracle metadata extractor:

```bash
python migration/oracle_extractor.py
```

Expected output:

```text
oracle_schema_metadata.json
```

The output contains extracted schema metadata for subsequent analysis.

The Oracle user must have the required dictionary-view and object access privileges.

### 9.2 Schema Analysis

The schema analyzer accepts metadata supplied as a Python object.

A typical usage pattern is:

```python
import json

from agents.schema_analyzer import SchemaAnalyzer

with open(
    "oracle_schema_metadata.json",
    encoding="utf-8"
) as file:
    metadata = json.load(file)

analyzer = SchemaAnalyzer()

schema = analyzer.analyze(
    schema_name=metadata["schema_name"],
    metadata=metadata["tables"]
)

print(analyzer.get_summary())
```

The exact input structure must match the extractor output and the current `SchemaAnalyzer` implementation.

### 9.3 Datatype Mapping

The datatype mapper evaluates Oracle datatypes and proposes PostgreSQL equivalents.

Example:

```python
from agents.datatype_mapper import DataTypeMapper

mapper = DataTypeMapper()

result = mapper.map_type(
    oracle_type="NUMBER",
    precision=10,
    scale=0
)

print(result)
```

Review the returned mapping and manual-review indicators before using the proposed datatype.

### 9.4 SQL Translation

Example:

```python
from agents.sql_translator import SQLTranslator

translator = SQLTranslator()

result = translator.translate(
    "SELECT NVL(employee_name, 'UNKNOWN') FROM employees"
)

print(result)
```

The translator performs conservative transformations and identifies constructs requiring manual review. It is not a complete Oracle SQL parser.

### 9.5 PostgreSQL Target Preparation

The PostgreSQL loader can be used to prepare target tables from supported PostgreSQL-compatible definitions.

Before execution, confirm:

- Target database connectivity.
- Correct target schema.
- Approved table definitions.
- Datatype compatibility.
- Required privileges.

The current prototype does not provide complete end-to-end data migration.

## 10. Running Unit Tests

Run all tests from the repository root:

```bash
python -m pytest tests/ -v
```

Run an individual test:

```bash
python -m pytest tests/test_schema_conversion.py -v
```

```bash
python -m pytest tests/test_datatype_mapping.py -v
```

```bash
python -m pytest tests/test_data_validation.py -v
```

Resolve any interface mismatches between test expectations and the actual implementation before treating the tests as passing.

## 11. Troubleshooting

| Problem | Possible
