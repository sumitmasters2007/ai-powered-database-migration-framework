

# Troubleshooting Guide

**Project:** AI-Powered Database Migration Framework  
**Author:** Sumit Gupta  
**Copyright:** © 2026 Sumit Gupta  
**Version:** 0.1.0  
**Initial Migration Path:** Oracle Database to PostgreSQL

---

## 1. Introduction

This document provides troubleshooting procedures for common problems encountered while installing, configuring, testing, and operating the AI-Powered Database Migration Framework.

The guide covers:

- Python environment and dependency problems.
- Oracle connectivity and metadata extraction.
- PostgreSQL connectivity and loading.
- Schema analysis and datatype mapping.
- SQL translation.
- Data validation.
- Migration orchestration.
- Security and performance issues.

The framework is under development. Some troubleshooting scenarios describe expected behavior for planned integrations and should not be interpreted as evidence that those capabilities are already implemented.

## 2. Python Environment Issues

### 2.1 Python Command Not Found

**Possible error:**

```text
python is not recognized as an internal or external command
```

**Possible cause:**
Python is not installed or its installation directory is missing from the PATH environment variable.

**Resolution:**

Verify Python installation:

```bash
python --version
```

Alternatively:

```bash
py --version
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Activate on Linux:

```bash
source venv/bin/activate
```

### 2.2 Module Not Found

**Possible error:**

```text
ModuleNotFoundError: No module named 'oracledb'
```

**Resolution:**

Install the required dependencies:

```bash
pip install oracledb "psycopg[binary]" pytest
```

Verify installation:

```bash
python -m pip list
```

### 2.3 Incorrect Python Environment

**Possible cause:**

Dependencies were installed in a different Python environment.

**Resolution:**

Check the active interpreter:

```bash
python -c "import sys; print(sys.executable)"
```

Install dependencies using the active interpreter:

```bash
python -m pip install oracledb "psycopg[binary]" pytest
```

## 3. Oracle Database Connectivity

### 3.1 Oracle Connection Failure

**Possible error:**

```text
DPY-6001: cannot connect to database
```

**Possible causes:**

- Incorrect username or password.
- Incorrect hostname or port.
- Invalid service name.
- Firewall restrictions.
- Database listener unavailable.
- Incorrect connection configuration.

**Resolution:**

Verify environment variables:

```bash
ORACLE_USER
ORACLE_PASSWORD
ORACLE_DSN
ORACLE_SCHEMA
ORACLE_METADATA_OUTPUT
```

Example DSN:

```text
dbhost.example.com:1521/ORCLPDB1
```

Test connectivity independently before running the extraction module.

### 3.2 Oracle Authentication Failure

**Possible error:**

```text
ORA-01017: invalid username/password; logon denied
```

**Resolution:**

1. Verify the database username.
2. Confirm the password.
3. Check account status.
4. Confirm the correct database service.
5. Validate authentication through an approved Oracle client.

Do not place passwords directly in source code.

### 3.3 Oracle Dictionary Access Denied

**Possible error:**

```text
ORA-00942: table or view does not exist
```

**Possible cause:**

The Oracle account does not have access to the required dictionary views.

**Resolution:**

Verify access to:

- ALL_TABLES
- ALL_TAB_COLUMNS
- ALL_CONSTRAINTS
- ALL_CONS_COLUMNS
- ALL_INDEXES
- ALL_IND_COLUMNS

Request only the required read privileges from the database administrator.

### 3.4 No Tables Extracted

**Possible causes:**

- Incorrect schema name.
- Schema contains no accessible tables.
- Object filtering is too restrictive.
- Metadata query returned no matching rows.

**Resolution:**

Verify the schema name and inspect the metadata extraction output.

Example query:

```sql
SELECT owner, table_name
FROM all_tables
WHERE owner = UPPER('YOUR_SCHEMA')
ORDER BY table_name;
```

Note: Uppercase normalization may not work for quoted, case-sensitive Oracle schema names.

## 4. PostgreSQL Connectivity

### 4.1 PostgreSQL Connection Refused

**Possible error:**

```text
connection refused
```

**Possible causes:**

- PostgreSQL service is stopped.
- Incorrect hostname or port.
- Firewall restrictions.
- PostgreSQL is not listening on the expected interface.

**Resolution:**

Verify the service and connection settings.

Check:

```text
POSTGRES_HOST
POSTGRES_PORT
POSTGRES_DB
POSTGRES_USER
POSTGRES_PASSWORD
POSTGRES_SCHEMA
```

Default PostgreSQL port:

```text
5432
```

### 4.2 PostgreSQL Authentication Failure

**Possible error:**

```text
password authentication failed for user
```

**Resolution:**

1. Verify the username.
2. Verify the password.
3. Check database access.
4. Review PostgreSQL authentication configuration.
5. Confirm that the account is permitted to connect.

### 4.3 Permission Denied

**Possible error:**

```text
permission denied for schema
```

**Possible cause:**

The PostgreSQL account lacks the required schema or table privileges.

**Resolution:**

Have the database administrator grant the minimum privileges required for the approved migration operations.

Avoid granting superuser access to the migration account.

## 5. Schema Analyzer Issues

### 5.1 Invalid Metadata Format

**Possible error:**

```text
ValueError: metadata must be a list
```

**Possible cause:**

The analyzer received metadata in an unexpected format.

**Resolution:**

Verify that the input contains a list of table metadata dictionaries.

### 5.2 Duplicate Table Names

**Possible issue:**

Multiple table definitions use the same normalized table name.

**Resolution:**

Review the source metadata and determine whether the duplicates represent different schemas or incorrect extraction results.

Do not silently discard conflicting definitions.

### 5.3 Missing Column Metadata

**Possible issue:**

A table is missing column definitions.

**Resolution:**

Check the source extraction query and confirm that the metadata file contains the expected columns.

## 6. Datatype Mapping Issues

### 6.1 NUMBER Mapping Requires Review

**Possible issue:**

Oracle NUMBER has no declared precision or scale.

**Explanation:**

An unconstrained Oracle NUMBER may contain values that do not fit safely into a PostgreSQL integer type.

**Resolution:**

1. Profile actual source values.
2. Determine the required precision and scale.
3. Check minimum and maximum values.
4. Select a suitable PostgreSQL numeric representation.
5. Validate boundary values after conversion.

### 6.2 DATE Conversion Differences

**Possible issue:**

Oracle DATE contains time information, while the target mapping uses a timestamp.

**Resolution:**

Use a PostgreSQL timestamp representation when preserving the Oracle date and time components is required.

Test:

- Date-only values.
- Time components.
- Fractional seconds where applicable.
- Time-zone assumptions.

### 6.3 SDO_GEOMETRY Requires Manual Review

**Possible issue:**

Oracle spatial data cannot be mapped directly to a standard PostgreSQL datatype.

**Resolution:**

Evaluate an appropriate PostgreSQL spatial strategy, including PostGIS where applicable.

Validate:

- Coordinate reference systems.
- Spatial metadata.
- Geometry types.
- Spatial indexes.
- Spatial query behavior.

### 6.4 Unsupported Datatype

**Possible issue:**

A source datatype has no automatic mapping.

**Resolution:**

The framework should flag the datatype for manual review rather than silently selecting an incompatible target type.

## 7. SQL Translation Issues

### 7.1 Oracle SQL Remains Unconverted

**Possible issue:**

The translator flags SQL statements containing unsupported Oracle-specific constructs.

Examples:

- CONNECT BY
- ROWNUM
- DECODE
- PIVOT
- Oracle outer join `(+)`
- DBMS packages

**Resolution:**

Review the flagged statement and implement an equivalent PostgreSQL expression or query structure.

### 7.2 Incorrect SQL Transformation

**Possible cause:**

A lexical or regular-expression replacement does not understand the full SQL grammar.

**Resolution:**

1. Preserve the original SQL.
2. Inspect the transformed SQL.
3. Compare source and target execution results.
4. Add a regression test.
5. Consider introducing a dialect-aware SQL parser.

Do not automatically execute transformed SQL in production.

### 7.3 SQL Translation Changes Literal Text

**Possible issue:**

A keyword inside a string literal or comment is modified.

**Resolution:**

Add a test case covering the literal or comment and verify that the translator preserves it.

## 8. Data Loading Issues

### 8.1 Table Creation Failure

**Possible causes:**

- Invalid target datatype.
- Invalid identifier.
- Insufficient privileges.
- Existing conflicting table definition.
- Unsupported source column definition.

**Resolution:**

Review the generated target DDL and compare it with the approved target schema.

### 8.2 Batch Insert Failure

**Possible causes:**

- Invalid data values.
- Datatype incompatibility.
- Constraint violations.
- Incorrect column ordering.
- Insufficient target privileges.

**Resolution:**

1. Identify the failed table and batch.
2. Capture the database error.
3. Inspect the rejected records securely.
4. Correct the mapping or data issue.
5. Retry using an approved transaction strategy.

### 8.3 Transaction Rollback

**Possible issue:**

An exception causes the current transaction to roll back.

**Resolution:**

Review the error before retrying.

Confirm whether earlier batches were committed and whether the retry process is safe against duplicate insertion.

Use explicit checkpoints and documented restart procedures for large migrations.

## 9. Data Validation Issues

### 9.1 Row Count Mismatch

**Possible issue:**

Source and target row counts differ.

**Possible causes:**

- Incomplete extraction.
- Failed inserts.
- Filtering differences.
- Concurrent source modifications.
- Incorrect table selection.

**Resolution:**

Compare table-level counts and investigate missing or additional records.

Ensure source and target counts represent the same logical snapshot.

### 9.2 Checksum Mismatch

**Possible issue:**

Source and target checksums differ.

**Possible causes:**

- Different serialization.
- Decimal formatting.
- Timestamp normalization.
- NULL handling.
- Character encoding.
- Different row ordering.
- Missing or modified records.

**Resolution:**

1. Confirm identical logical datasets.
2. Use consistent column ordering.
3. Normalize data types consistently.
4. Apply deterministic row ordering.
5. Compare row-level hashes where appropriate.

### 9.3 Schema Validation Failure

**Possible issue:**

Expected and actual target schema definitions do not match.

**Resolution:**

Review:

- Column names.
- Datatypes.
- Precision and scale.
- Nullability.
- Constraints.
- Expected mapped target definitions.

Do not compare original Oracle datatype names directly with PostgreSQL datatype names when a conversion mapping is expected.

## 10. Migration Orchestrator Issues

### 10.1 Component Interface Mismatch
