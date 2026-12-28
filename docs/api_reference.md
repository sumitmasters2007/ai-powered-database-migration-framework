

# API Reference

**Project:** AI-Powered Database Migration Framework  
**Author:** Sumit Gupta  
**Copyright:** © 2026 Sumit Gupta  
**Version:** 0.1.0  
**Initial Migration Path:** Oracle Database to PostgreSQL

---

## 1. Introduction

This document describes the Python interfaces used by the AI-Powered Database Migration Framework.

The initial prototype is organized into four primary areas:

- `agents/` – schema analysis, datatype mapping, SQL translation, and validation coordination.
- `migration/` – source extraction, target loading, and migration orchestration.
- `validation/` – schema, row-count, checksum, and performance validation.
- `benchmarks/` – migration benchmarking and reporting.

The examples below describe the intended interfaces of the previously developed prototype. Verify method signatures and return structures against the actual repository source before treating this document as a definitive generated API specification.

## 2. Architecture Overview

```text
ai-powered-database-migration-framework/
│
├── agents/
│   ├── schema_analyzer.py
│   ├── datatype_mapper.py
│   ├── sql_translator.py
│   └── validation_agent.py
│
├── migration/
│   ├── oracle_extractor.py
│   ├── postgresql_loader.py
│   └── migration_orchestrator.py
│
├── validation/
│   ├── schema_validation.py
│   ├── row_count_validation.py
│   ├── checksum_validation.py
│   └── performance_validation.py
│
└── benchmarks/
    └── benchmark_report.py
```

## 3. Schema Analyzer API

**Module:** `agents/schema_analyzer.py`

**Purpose:** Analyze extracted database schema metadata and construct structured representations of database tables, columns, constraints, and indexes.

### Class: `SchemaAnalyzer`

| Method | Description |
|---|---|
| `analyze(schema_name, metadata)` | Analyze supplied schema metadata |
| `get_summary()` | Return schema analysis summary |
| `get_table(table_name)` | Retrieve a table by name |
| `export_json()` | Export analyzed metadata as a dictionary |

### Example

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

table = analyzer.get_table("EMPLOYEES")

print(table)

exported = analyzer.export_json()

print(exported)
```

### Metadata Input

The analyzer accepts a list of table metadata dictionaries.

Conceptual structure:

```json
{
  "table_name": "EMPLOYEES",
  "columns": [],
  "constraints": [],
  "indexes": []
}
```

### Output

The analyzer constructs structured metadata objects representing:

- Table information.
- Column definitions.
- Constraint definitions.
- Index definitions.

The analyzer processes supplied metadata; database connectivity is handled separately by the extraction component.

## 4. Datatype Mapper API

**Module:** `agents/datatype_mapper.py`

**Purpose:** Recommend PostgreSQL datatypes for Oracle source datatypes.

### Class: `DataTypeMapper`

Primary operation:

```python
map_type(
    oracle_type,
    precision=None,
    scale=None,
    length=None
)
```

Additional capabilities include batch mapping, summary generation, and JSON reporting.

### Example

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

### Example Mapping

| Oracle datatype | PostgreSQL candidate |
|---|---|
| NUMBER(10,0) | BIGINT |
| NUMBER(10,2) | NUMERIC(10,2) |
| VARCHAR2(100) | VARCHAR(100) |
| DATE | TIMESTAMP WITHOUT TIME ZONE |
| RAW(16) | BYTEA |
| CLOB | TEXT |

### Manual Review

The mapper can flag complex or ambiguous types, including:

- XMLTYPE.
- SDO_GEOMETRY.
- BFILE.
- ANYDATA.
- Unconstrained NUMBER.
- Types requiring application-specific semantics.

A mapping recommendation is not proof of semantic equivalence.

## 5. SQL Translator API

**Module:** `agents/sql_translator.py`

**Purpose:** Apply conservative transformations to selected Oracle SQL constructs and identify unsupported constructs.

### Class: `SQLTranslator`

Primary operation:

```python
translate(sql)
```

### Example

```python
from agents.sql_translator import SQLTranslator

translator = SQLTranslator()

oracle_sql = """
SELECT NVL(employee_name, 'UNKNOWN')
FROM employees
"""

result = translator.translate(oracle_sql)

print(result)
```

### Supported Basic Transformations

| Oracle | PostgreSQL candidate |
|---|---|
| NVL | COALESCE |
| SYSDATE | CURRENT_TIMESTAMP |
| SYSTIMESTAMP | CURRENT_TIMESTAMP |
| LENGTHB | OCTET_LENGTH |
| MINUS | EXCEPT |

### Manual Review Constructs

- DECODE.
- CONNECT BY.
- START WITH.
- ROWNUM.
- PIVOT.
- UNPIVOT.
- Oracle outer join syntax.
- PL/SQL packages.
- BULK COLLECT.
- FORALL.

The translator is not a complete SQL parser or semantic equivalence engine.

## 6. Validation Agent API

**Module:** `agents/validation_agent.py`

**Purpose:** Coordinate validation operations and consolidate validation findings.

The prototype supports coordination of:

- Schema validation.
- Row-count validation.
- Checksum validation.
- Consolidated reporting.

The agent operates on supplied metadata and validation results. It does not independently establish database connectivity.

### Conceptual Workflow

```text
Source Metadata
      |
      v
Target Metadata
      |
      v
Schema Validation
      |
      v
Row Count Validation
      |
      v
Checksum Validation
      |
      v
Consolidated Report
```

## 7. Oracle Extractor API

**Module:** `migration/oracle_extractor.py`

**Purpose:** Retrieve Oracle schema metadata through the `python-oracledb` driver.

### Configuration

Required environment variables:

```text
ORACLE_USER
ORACLE_PASSWORD
ORACLE_DSN
ORACLE_SCHEMA
ORACLE_METADATA_OUTPUT
```

### Example Execution

```bash
python migration/oracle_extractor.py
```

### Extraction Scope

The current prototype extracts metadata from selected Oracle dictionary views:

- ALL_TABLES.
- ALL_TAB_COLUMNS.
- ALL_CONSTRAINTS.
- ALL_CONS_COLUMNS.
- ALL_INDEXES.
- ALL_IND_COLUMNS.

### Output

The extractor writes structured JSON metadata for subsequent schema analysis.

It does not currently constitute a complete extraction engine for every Oracle database object or table-data migration scenario.

## 8. PostgreSQL Loader API

**Module:** `migration/postgresql_loader.py`

**Purpose:** Prepare supported PostgreSQL target tables and insert supplied records.

### Configuration

Required environment variables:

```text
POSTGRES_HOST
POSTGRES_PORT
POSTGRES_DB
POSTGRES_USER
POSTGRES_PASSWORD
POSTGRES_SCHEMA
```

### Primary Operations

The prototype provides operations for:

- Connecting to PostgreSQL.
- Creating supported target tables.
- Inserting rows in batches.
- Managing transaction outcomes.
- Closing database connections.

### Conceptual Example

```python
from migration.postgresql_loader import PostgreSQLLoader

loader = PostgreSQLLoader()

loader.connect()

try:
    loader.insert_rows(
        table_name="employees",
        columns=["employee_id", "employee_name"],
        rows=[
            (1, "John"),
            (2, "Mary")
        ]
    )
finally:
    loader.disconnect()
```

The example illustrates the intended workflow. Confirm the actual constructor and method signatures in the current implementation before execution.

The loader does not automatically convert Oracle table data or guarantee compatibility for arbitrary source datatypes.

## 9. Migration Orchestrator API

**Module:** `migration/migration_orchestrator.py`

**Purpose:** Coordinate the initial schema assessment and PostgreSQL target preparation workflow.

### Responsibilities

- Invoke Oracle metadata extraction.
- Analyze source schema metadata.
- Apply datatype mapping.
- Identify manual-review requirements.
- Prepare supported PostgreSQL target definitions.

### Conceptual Workflow

```text
Oracle Extractor
       |
       v
Schema Analyzer
       |
       v
Datatype Mapper
       |
       v
Compatibility Assessment
       |
       v
PostgreSQL Loader
       |
       v
Target Schema Preparation
```

The current orchestrator represents an initial prototype workflow rather than a complete production migration engine.

## 10. Schema Validation API

**Module:** `validation/schema_validation.py`

**Purpose:** Compare source and target schema definitions.

Expected validation areas:

- Missing tables.
- Unexpected tables.
- Missing columns.
- Unexpected columns.
- Datatype differences.
- Nullability differences.

### Conceptual Input

```json
{
  "tables": [
    {
      "name": "EMPLOYEES",
      "columns": [
        {
          "name": "EMPLOYEE_ID",
          "data_type": "BIGINT",
          "nullable": false
        }
      ]
    }
  ]
}
```

### Expected Result

The validation report should identify:

- Matching objects.
- Missing objects.
- Unexpected objects.
- Datatype mismatches.
- Nullability mismatches.

Schema comparison must account for expected source-to-target datatype transformations rather than assuming that Oracle and PostgreSQL type names will match exactly.

## 11. Row Count Validation API

**Module:** `validation/row_count_validation.py`

**Purpose:** Compare source and target row counts.

Conceptual input:

```python
source_counts = {
    "EMPLOYEES": 1000,
    "DEPARTMENTS": 50
}

target_counts = {
    "EMPLOYEES": 1000,
    "DEPARTMENTS": 50
}
```

Expected validation:

- Matching row counts.
- Mismatched row counts.
- Missing target tables.
- Unexpected target tables.

The component compares supplied counts; database querying must be performed by the caller or a database adapter.

## 12. Checksum Validation API

**Module:** `validation/checksum_validation.py`

**Purpose:** Calculate and compare deterministic checksums for supplied table data.

Expected capabilities:

- Row-level hashing.
- Table-level checksums.
- Data normalization.
- Source and target comparison.

Example:

```python
from validation.checksum_validation import ChecksumValidator

validator = ChecksumValidator()

# Supply source and target records using the
# actual interface defined in the implementation.
```

### Important Considerations

Checksum comparison requires consistent:

- Column ordering.
- Character encoding.
- NULL representation.
- Numeric normalization.
- Timestamp normalization.
- Binary data representation.
- Row ordering or deterministic key selection.

A matching checksum is meaningful only when the serialization and normalization methods are consistent.

## 13. Performance Validation API

**Module:** `validation/performance_validation.py`

**Purpose:** Compare supplied source and target performance measurements.

Potential metrics:

- Query execution time.
- Throughput.
- Migration duration.
- Resource utilization.

The component compares supplied measurements. It does not independently collect database execution plans or workload statistics.

## 14. Benchmark Reporting API

**Module:** `benchmarks/benchmark_report.py`

**Purpose:** Generate benchmark summaries from supplied JSON or CSV experiment results.

Expected reporting areas:

- Migration duration.
- Throughput.
- Query execution time.
- Validation results.
- Comparative performance summaries.

Example:

```bash
python benchmarks/benchmark_report.py --help
```

Consult the script's command-line arguments for the exact supported invocation.

Benchmark reports must use actual experimental measurements. Illustrative CSV data must not be presented as verified research findings.

## 15. Exception Handling and Logging

All database-facing modules should follow consistent error-handling practices.

Recommended requirements:

- Use explicit database exception handling.
- Close database connections reliably.
- Roll back failed transactions when appropriate.
- Avoid logging passwords and sensitive data.
- Record migration correlation identifiers.
- Preserve actionable error messages.
- Distinguish validation failures from connection failures.

## 16. API Development Roadmap

| Capability | Current status |
|---|---|
| Schema analyzer | Prototype |
| Datatype mapper | Prototype |
| SQL translator | Prototype |
| Oracle metadata extractor | Prototype |
| PostgreSQL loader | Prototype |
| Migration orchestrator | Prototype |
| Schema validation | Prototype |
| Row-count validation | Prototype |
| Checksum validation | Prototype |
| Performance comparison | Prototype |
| AI provider interface | Planned |
| AI SQL recommendation API | Planned |
| Multi-agent orchestration | Future |

## 17. Conclusion

This API reference establishes a common documentation baseline for the framework's initial Python modules.

As the implementation evolves, the API contracts should be updated to reflect verified method signatures, input schemas, return types, exceptions, and integration behavior.

Future versions will expand the reference to cover AI providers, database adapters, migration execution, and enterprise validation interfaces.

---

**Author:** Sumit Gupta  
**Copyright:** © 2026 Sumit Gupta  
**Repository:** `ai-powered-database-migration-framework`

