# Digital Wallet / Payment System — Project Requirements

**Goal:** Build a backend service that mimics core mechanics of PayPay/Rakuten Pay-style digital wallets, demonstrating transactional integrity, concurrency safety, and clean API design in Java + Spring Boot + SQL.

**Target audience for this project:** Japanese fintech/e-commerce engineering teams (PayPay, Rakuten, LINE, Mercari). The emphasis is on _correctness under concurrency_ and _financial data integrity_, not UI polish.

----------

## 1. Tech Stack

-   **Language:** Java 17+
-   **Framework:** Spring Boot 3.x
-   **Persistence:** Spring Data JPA + Hibernate
-   **Database:** PostgreSQL
-   **Migration tool:** Flyway or Liquibase
-   **Testing:** JUnit 5, Mockito, Testcontainers (for real Postgres in integration tests — important, don't mock the DB for concurrency tests)
-   **Build tool:** Maven or Gradle
-   **Auth:** Spring Security + JWT
-   **Docs:** springdoc-openapi (Swagger UI)
-   **Optional stretch:** Docker Compose (app + Postgres + Redis), Kafka/RabbitMQ for async settlement events

----------

## 2. Core Domain Concepts

**User**

Holds the user's information and hashed password

**Account**

Belongs to a user, holds a balance in a single currency (start with JPY only, no decimals — simplifies math)

**Transaction**

An immutable record of money movement. Never update a transaction — only insert new ones (append-only ledger)

**Idempotency Key**

A client-supplied unique key that prevents the same operation (e.g., "charge ¥1000") from being executed twice on retry

**Ledger Entry**

Double-entry bookkeeping: every transaction creates two entries — a debit and a credit — that must always net to zero

----------

## 3. Functional Requirements

### 3.1 User & Account Management

-   Register a user (email, password, hashed with BCrypt)
-   Login → issue JWT
-   Each user has exactly one wallet account, auto-created on registration
-   View current balance
-   View transaction history (paginated, filterable by date range and type)

### 3.2 Core Money Operations

-   **Deposit** — add funds to own account (simulate a top-up, no real payment gateway needed)
-   **Withdraw** — remove funds, must fail if balance insufficient
-   **Transfer** — move funds from one user's account to another
    -   Must be atomic: either both accounts update or neither does
    -   Must reject if sender balance < amount
    -   Must handle the case where sender and receiver are the same account (reject)
-   **Transaction history** — every operation produces an auditable record

### 3.3 Idempotency

-   Every mutating endpoint (`deposit`, `withdraw`, `transfer`) accepts an `Idempotency-Key` header
-   If the same key is submitted twice, return the **original result**, don't re-execute the operation
-   Store idempotency keys with their result in a dedicated table, scoped per-user
-   Design question to answer in your README: what happens if two requests with the same key arrive _simultaneously_? (Hint: unique constraint on the key + catch the constraint violation)

### 3.4 Concurrency Safety

-   Simulate two simultaneous withdrawal requests that would both succeed individually but together overdraw the account — your system must allow only one
-   Implement this using **either**:
    -   Pessimistic locking (`SELECT ... FOR UPDATE`) — simpler to reason about
    -   Optimistic locking (`@Version` field in JPA) with retry logic — more scalable, more interesting to discuss in interviews
-   Write an actual test that fires concurrent requests (via `ExecutorService` or Testcontainers) and asserts the final balance is correct

### 3.5 Double-Entry Ledger

-   Instead of just updating a `balance` column directly, model transactions properly:
    -   `ledger_entries` table: `id, account_id, transaction_id, amount, type (DEBIT/CREDIT), created_at`
    -   The `accounts.balance` is either (a) a materialized value kept in sync via the transaction, or (b) computed on the fly as `SUM(credits) - SUM(debits)` — try implementing both and compare performance
-   This is the single feature that most separates a "toy CRUD app" from something that reads like real fintech engineering

### 3.6 Admin / Reporting (stretch goal)

-   Daily transaction volume report (SQL aggregate query — good place to show raw SQL skill, not just JPA)
-   Detect accounts with negative balance (should never happen — write a query that proves your integrity constraints hold)

----------

## 4. Non-Functional Requirements

-   **Data integrity over speed** — prefer correctness (transactions, constraints) over premature optimization
-   **All money fields:** use `BigDecimal` or integer minor units (never `float`/`double` for currency)
-   **Validation:** Bean Validation (`@NotNull`, `@Positive`) on all request DTOs
-   **Error handling:** consistent error response shape via `@ControllerAdvice` / `@ExceptionHandler` (e.g., `INSUFFICIENT_FUNDS`, `IDEMPOTENCY_CONFLICT`, `ACCOUNT_NOT_FOUND`)
-   **Logging:** structured logging on every money-moving operation (for audit trail realism)
-   **Testing coverage:** unit tests for service logic + integration tests for concurrency and DB constraints (this matters more than % coverage)