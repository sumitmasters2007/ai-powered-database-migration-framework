# Database Performance Comparison Report

**Project:** AI-Powered Database Migration Framework  
**Researcher:** Sumit Gupta  
**Migration Direction:** Oracle Database to PostgreSQL  
**Copyright:** © 2026 Sumit Gupta

## 1. Purpose

This report defines a methodology for evaluating database performance before and after heterogeneous migration.

The objective is to determine whether the migrated PostgreSQL database delivers acceptable performance for representative application workloads.

The comparison evaluates:

- Query response time.
- Transaction throughput.
- CPU and memory utilization.
- Database I/O.
- Query execution plans.
- Index effectiveness.
- Data loading performance.
- Resource consumption.

Actual performance findings must be populated using completed benchmark experiments.

## 2. Test Environment

Record the following information before executing performance tests.

| Configuration | Oracle Source | PostgreSQL Target |
|---|---|---|
| Database version | `[Oracle version]` | `[PostgreSQL version]` |
| Deployment | `[Deployment type]` | `[Deployment type]` |
| CPU | `[CPU allocation]` | `[CPU allocation]` |
| Memory | `[RAM allocation]` | `[RAM allocation]` |
| Storage | `[Storage configuration]` | `[Storage configuration]` |
| Database size | `[Size]` | `[Size]` |
| Character set | `[Character set]` | `[Encoding]` |
| Dataset | `[Dataset ID]` | `[Dataset ID]` |

Ensure both systems use comparable resources and equivalent datasets.

## 3. Performance Test Categories

### 3.1 Read Performance

Evaluate representative SELECT statements:

- Primary-key lookups.
- Range scans.
- Full table scans.
- Multi-table joins.
- Aggregation queries.
- Subqueries.
- Analytical queries.

### 3.2 Write Performance

Evaluate:

- Single-row INSERT operations.
- Batch INSERT operations.
- UPDATE operations.
- DELETE operations.
- Bulk loading.
- Transaction commit performance.

### 3.3 Mixed Workload Performance

Simulate realistic application activity combining:

- Concurrent reads.
- Concurrent writes.
- Transaction processing.
- Reporting queries.
- Background operations.

### 3.4 Data Loading Performance

Measure the time required to load the migrated dataset into PostgreSQL.

Record:

- Total rows loaded.
- Total data volume.
- Batch size.
- Parallel workers.
- Loading duration.
- Failed rows.
- Retry count.

## 4. Performance Metrics

| Metric | Description |
|---|---|
| Average execution
