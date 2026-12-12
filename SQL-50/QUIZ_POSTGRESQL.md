# Database Transactions & Backend Concurrency — 50 Interview Questions

Link: <a href ="https://drive.google.com/file/d/13r3seiJZvCeB4bj66UOAIvGZ67TqaYAF/view?usp=sharing"> Click Here </a>

A practical backend interview preparation quiz covering PostgreSQL transactions, ACID properties, isolation levels, concurrency control, locking, transaction management in Node.js, WAL, durability, idempotency, and production failure scenarios.

## Overview

This quiz contains **50 questions**, divided into three progressive parts. It is designed to test both conceptual understanding and practical backend engineering knowledge.

| Part | Questions | Focus |
|---|---:|---|
| Part 1 | 1–20 | Transaction fundamentals, ACID, isolation levels, MVCC, and basic concurrency |
| Part 2 | 21–40 | Snapshot isolation, concurrent balance updates, row-level locking, deadlocks, and serialization |
| Part 3 | 41–50 | Node.js PostgreSQL transactions, WAL durability, idempotency, retries, and production failures |
| **Total** | **50** | **Database transactions and backend concurrency** |

## Topics Covered

### 1. Transaction Fundamentals
- Database transactions
- `BEGIN`, `COMMIT`, and `ROLLBACK`
- ACID properties
- Transaction atomicity and durability

### 2. PostgreSQL Isolation & MVCC
- READ COMMITTED
- REPEATABLE READ
- SERIALIZABLE
- Snapshot isolation
- Multi-Version Concurrency Control (MVCC)
- Dirty reads, non-repeatable reads, and phantom reads
- Write skew and serialization anomalies

### 3. Concurrency & Locking
- Lost updates
- Concurrent account balance modifications
- `SELECT FOR UPDATE`
- Row-level locks
- Deadlocks and SQLSTATE `40P01`
- `SKIP LOCKED`
- Consistent lock ordering
- Optimistic concurrency control

### 4. Node.js & PostgreSQL
- Transaction handling with the `pg` library
- Connection pooling
- Transaction-scoped database connections
- Error handling and rollback
- Safe transaction retries

### 5. Production-Grade Database Engineering
- Write-Ahead Logging (WAL)
- Crash recovery and durability
- `synchronous_commit`
- Idempotency keys
- Duplicate payment prevention
- Transactional outbox pattern
- Saga pattern and compensating actions
- Long-running transactions and VACUUM

## Quiz Format

- **50 questions** across three parts.
- Single-select questions.
- Multi-select questions.
- True/False questions.
- Scenario-based questions inspired by real backend systems.
- Answers and explanations can be reviewed while practising.

## Recommended Practice Strategy

1. Attempt each part without looking at the answers.
2. Explain the reasoning behind every answer.
3. Write SQL examples for concurrency-related scenarios.
4. Practise implementing transactions using Node.js and PostgreSQL.
5. Revisit incorrect answers and understand the underlying database behaviour.
6. Try explaining production failure scenarios as you would in a backend engineering interview.

## Who Is This For?

- Backend Developer candidates
- Node.js Developer candidates
- Software Engineer I / SDE-1 candidates
- Developers preparing for PostgreSQL interviews
- Engineers working with financial transactions, payments, and concurrent systems

## Learning Objective

The goal is not just to memorise PostgreSQL commands. It is to understand how databases behave when multiple requests execute simultaneously, how to preserve data consistency, and how to design reliable backend systems that handle failures safely.

**Core principle: Correctness under concurrency matters more than simply making a query work.**
