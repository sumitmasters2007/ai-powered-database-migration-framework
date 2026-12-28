

# Supported Databases and Compatibility Matrix

**Project:** AI-Powered Database Migration Framework  
**Author:** Sumit Gupta  
**Copyright:** © 2026 Sumit Gupta  
**Version:** 0.1.0  
**Initial Migration Path:** Oracle Database to PostgreSQL

---

## 1. Introduction

The AI-Powered Database Migration Framework is designed to support heterogeneous database migrations across enterprise and cloud database platforms.

The initial development focus is Oracle Database to PostgreSQL migration. The architecture is intended to support additional relational and cloud database platforms through modular database adapters.

This document identifies:

- Source and target database platforms.
- Supported migration paths.
- Datatype compatibility.
- SQL conversion coverage.
- Database-specific limitations.
- Planned platform integrations.

**Important:** A database platform listed as a future target does not imply that its migration adapter has already been implemented or tested.

## 2. Database Platform Overview

### 2.1 Initial Platforms

<text weight="semibold">Source database</text>

<row align=center gap={3}>
  <AsyncImage query="Oracle Database logo" aspectRatio="1:1" maxWidth="64px" fit="contain"/>
  <box flex="1" gap={1}>
    **Oracle Database**

    Enterprise relational database and initial migration source.
  </box>
</row>

<text weight="semibold">Target database</text>
<row align=center gap={3}>
  <AsyncImage query="PostgreSQL elephant logo" aspectRatio="1:1" maxWidth="64px" fit="contain"/>
  <box flex="1" gap={1}>
    **PostgreSQL**

    Open-source relational database and initial migration target.
  </box>
</row>

### 2.2 Planned Additional Platforms

<grid columns={2} gap={3}>
  <grid-item>
    <AsyncImage query="Amazon Aurora database logo" aspectRatio="16:9" fit="contain"/>
    **Amazon Aurora**
    <caption>Planned target integration</caption>
  </grid-item>
  <grid-item>
    <AsyncImage query="Microsoft SQL Server logo" aspectRatio="16:9" fit="contain"/>
    **Microsoft SQL Server**
    <caption>Planned source/target integration</caption>
  </grid-item>
  <grid-item>
    <AsyncImage query="MySQL database logo" aspectRatio="16:9" fit="contain"/>
    **MySQL**
    <caption>Planned source/target integration</caption>
  </grid-item>
  <grid-item>
    <AsyncImage query="Snowflake data platform logo" aspectRatio="16:9" fit="contain"/>
    **Snowflake**
    <caption>Planned target integration</caption>
  </grid-item>
  <grid-item>
    <AsyncImage query="Amazon Redshift logo" aspectRatio="16:9" fit="contain"/>
    **Amazon Redshift**
    <caption>Planned target integration</caption>
  </grid-item>
  <grid-item>
    <AsyncImage query="MongoDB logo" aspectRatio="16:9" fit="contain"/>
    **MongoDB**
    <caption>Future non-relational integration</caption>
  </grid-item>
</grid>

## 3. Migration Compatibility Matrix

| Source | Target | Status |
|---|---|---|
| Oracle Database | PostgreSQL | Initial prototype |
| Oracle Database | Amazon Aurora PostgreSQL-Compatible | Planned |
| Oracle Database | MySQL | Planned |
| Oracle Database | Microsoft SQL Server | Planned |
| SQL Server | PostgreSQL | Planned |
| MySQL | PostgreSQL | Planned |
| PostgreSQL | Oracle Database | Future |
| Oracle Database | Snowflake | Future |
| Oracle Database | Amazon Redshift | Future |
| Relational databases | MongoDB | Research extension |

Amazon Aurora PostgreSQL-Compatible is treated as a PostgreSQL-compatible target, but its operational characteristics and supported extensions must be evaluated separately.

## 4. Oracle to PostgreSQL Datatype Compatibility

The following table provides candidate datatype mappings.

| Oracle datatype | PostgreSQL candidate | Considerations |
|---|---|---|
| VARCHAR2(n) | VARCHAR(n) | Check BYTE/CHAR length semantics |
| NVARCHAR2(n) | VARCHAR(n) | Verify encoding and application behavior |
| CHAR(n) | CHAR(n) | Check padding behavior |
| NCHAR(n) | CHAR(n) | Verify character semantics |
| NUMBER(p,0) | SMALLINT / INTEGER / BIGINT | Select based on precision and range |
| NUMBER(p,s) | NUMERIC(p,s) | Validate precision and scale |
| NUMBER | NUMERIC | Review unconstrained precision |
| FLOAT | DOUBLE PRECISION | Verify precision requirements |
| BINARY_FLOAT | REAL | Validate numeric behavior |
| BINARY_DOUBLE | DOUBLE PRECISION | Validate numeric behavior |
| DATE | TIMESTAMP WITHOUT TIME ZONE | Oracle DATE includes time |
| TIMESTAMP | TIMESTAMP | Validate fractional precision |
| TIMESTAMP WITH TIME ZONE | TIMESTAMP WITH TIME ZONE | Validate time-zone semantics |
| TIMESTAMP WITH LOCAL TIME ZONE | Requires explicit strategy | Session and time-zone behavior differ |
| CLOB | TEXT | Validate large-object handling |
| NCLOB | TEXT | Validate encoding |
| BLOB | BYTEA | Consider large-object requirements |
| RAW(n) | BYTEA | Validate maximum size |
| LONG | TEXT | Legacy datatype; conversion review required |
| LONG RAW | BYTEA | Legacy datatype; conversion review required |
| XMLTYPE | XML | Validate Oracle XML features |
| ROWID | TEXT or application-specific representation | Physical row identifiers are not equivalent |
| UROWID | TEXT or application-specific representation | Requires semantic review |
| SDO_GEOMETRY | PostGIS geometry/geography | Requires spatial conversion strategy |
| BFILE | External storage reference | Requires redesign |

The mappings are recommendations and must be validated against actual application requirements.

## 5. Oracle SQL Conversion Coverage

### 5.1 Candidate Automatically Convertible Constructs

The current deterministic SQL translator includes basic transformations such as:

| Oracle construct | PostgreSQL equivalent |
|---|---|
| NVL(a,b) | COALESCE(a,b) |
| SYSDATE | CURRENT_TIMESTAMP |
| SYSTIMESTAMP | CURRENT_TIMESTAMP |
| LENGTHB(value) | OCTET_LENGTH(value) |
| MINUS | EXCEPT |

These transformations require testing for semantic equivalence in their specific SQL contexts.

### 5.2 Constructs Requiring Manual Review

| Oracle construct | Migration consideration |
|---|---|
| DECODE | CASE expression conversion |
| ROWNUM | LIMIT or ROW_NUMBER() |
| CONNECT BY | Recursive CTE |
| START WITH | Recursive CTE |
| PIVOT | Conditional aggregation or equivalent |
| UNPIVOT | VALUES or lateral operations |
| Oracle outer join `(+)` | Explicit JOIN syntax |
| BULK COLLECT | PL/pgSQL or application redesign |
| FORALL | Set-based SQL or procedural redesign |
| DBMS packages | PostgreSQL extension or application replacement |
| UTL packages | External service or application replacement |
| PRAGMA | PostgreSQL-specific implementation |
| PL/SQL packages | Functions, procedures, schemas, or application redesign |

The current translator identifies several Oracle-specific constructs but does not implement complete semantic conversion for all of them.

## 6. Database-Specific Considerations

### 6.1 Oracle Database

Important migration considerations:

- PL/SQL packages and dependencies.
- Sequences and identity columns.
- Triggers.
- Materialized views.
- Database links.
- Synonyms.
- Partitioning.
- Function-based indexes.
- Advanced queues.
- Spatial data.
- XML processing.
- Oracle-specific security policies.

### 6.2 PostgreSQL

Important target considerations:

- Schema and ownership management.
- Sequences and identity columns.
- Functions and procedures.
- Extensions.
- Index types.
- Partitioning.
- JSON and JSONB.
- Full-text search.
- PostGIS spatial capabilities.
- Collation and character encoding.
- Transaction isolation.

### 6.3 Amazon Aurora PostgreSQL-Compatible

Additional considerations:

- Aurora-specific operational architecture.
- Parameter groups.
- Extension availability.
- Storage and scaling characteristics.
- Backup and recovery behavior.
- Replication and failover.
- Differences from standard PostgreSQL deployments.

### 6.4 Microsoft SQL Server

Potential migration challenges:

- T-SQL stored procedures.
- Identity columns.
- SQL Server-specific functions.
- Collation behavior.
- XML and spatial types.
- SQL Server Agent jobs.
- Linked servers.

### 6.5 MySQL

Potential migration challenges:

- AUTO_INCREMENT.
- ENUM and SET.
- Stored procedures.
- Triggers.
- JSON behavior.
- Character sets and collations.
- SQL mode differences.

### 6.6 Snowflake and Amazon Redshift

These platforms require additional warehouse-specific migration capabilities.

Important considerations:

- Analytical workloads.
- Distribution and clustering.
- Columnar storage.
- Semi-structured data.
- ELT pipelines.
- Workload optimization.
- Query compatibility.

### 6.7 MongoDB

MongoDB is a document database rather than a relational database.

Migration requires additional capabilities such as:

- Document structure analysis.
- Nested JSON conversion.
- Relationship discovery.
- Relational-to-document modeling.
- Index strategy conversion.
- Aggregation pipeline translation.

This should be treated as a separate research and engineering extension.

## 7. Platform Adapter Architecture

Each database integration should implement a common adapter interface.

Proposed structure:

```text
adapters/
├── base_adapter.py
├── oracle/
│   ├── oracle_adapter.py
│   └── oracle_metadata.py
├── postgresql/
│   ├── postgresql_adapter.py
│   └── postgresql_metadata.py
├── mysql/
│   └── mysql_adapter.py
├── sqlserver/
│   └── sqlserver_adapter.py
└── cloud/
    ├── aurora_adapter.py
    ├── snowflake_adapter.py
    └── redshift_adapter.py
```

Proposed base interface:

```python
from abc import ABC, abstractmethod
from typing import Any


class DatabaseAdapter(ABC):

    @abstractmethod
    def connect(self) -> None:
        raise NotImplementedError

    @abstractmethod
    def disconnect(self) -> None:
        raise NotImplementedError

    @abstractmethod
    def extract_schema(self) -> dict[str, Any]:
        raise NotImplementedError

    @abstractmethod
    def execute_query(self, query: str) -> Any:
        raise NotImplementedError

    @abstractmethod
    def get_database_version(self) -> str:
        raise NotImplementedError
```

Production adapters should also define transaction handling, identifier quoting, error normalization, capability discovery, and security requirements.

## 8. Compatibility Assessment Process

Before starting a migration, the framework should perform the following checks:

1. Identify source and target database platforms.
2. Retrieve database versions.
3. Analyze source schema metadata.
4. Identify unsupported datatypes.
5. Detect database-specific SQL constructs.
6. Identify procedural dependencies.
7. Assess target platform capabilities.
8. Generate a compatibility report.
9. Identify objects requiring manual intervention.
10. Obtain migration approval.

The assessment should produce a report containing:

- Total database objects.
- Supported objects.
- Objects requiring manual review.
- Unsupported objects.
- Datatype conversion findings.
- SQL conversion findings.
- Dependency risks.
- Recommended remediation.

## 9. Known Limitations

The initial prototype has the following limitations:

- Initial focus is Oracle-to-PostgreSQL migration.
- Metadata extraction does not cover every Oracle object type.
- Datatype mapping requires manual review for complex types.
- SQL translation uses conservative deterministic transformations.
- Full PL/SQL package conversion is not implemented.
- Full data migration orchestration is not implemented.
- Cloud-specific adapters are not yet implemented.
- AI provider integration remains planned.
- Performance optimization recommendations require experimental validation.

These limitations should be updated as functionality is implemented and tested.

## 10. Future Roadmap

| Phase | Enhancement | Status |
|---|---|---|
| 1 | Oracle metadata extraction | Prototype |
| 2 | Oracle datatype mapping | Prototype |
| 3 | Basic SQL translation | Prototype |
| 4 | PostgreSQL schema preparation | Prototype |
| 5 | Advanced Oracle object conversion | Planned |
| 6 | AI-assisted SQL translation | Planned |
| 7 | Oracle to Aurora migration | Planned |
| 8 | SQL Server and MySQL adapters | Planned |
| 9 | Snowflake and Redshift integration | Future |
| 10 | MongoDB migration capabilities | Research extension |

## 11. Conclusion

A modular database compatibility architecture provides a foundation for heterogeneous database migration.

The initial Oracle-to-PostgreSQL implementation establishes the prototype's core schema analysis, datatype mapping, SQL translation, and validation capabilities.

Additional database platforms will require dedicated adapters, compatibility testing, and workload-specific migration strategies.

The long-term objective is to develop a reusable framework that supports secure, explainable, and validated database modernization across enterprise and cloud platforms.

---

**Author:** Sumit Gupta  
**Copyright:** © 2026 Sumit Gupta  
**Repository:** `ai-powered-database-migration-framework`

