
# Irreplaceable Backend Engineer Roadmap

**For:** Ritam Maty
**Start date:** December 2026
**Total time:** about 8 months (flexible)
**Main goal:** Become a backend engineer that a company cannot easily replace, even when new technologies and AI tools arrive.

---

## How to Use This File

1. Read **Part 1** once (the big idea).
2. Follow **Part 2** phase by phase, in order. Do not skip.
3. Every phase has: **Why → What to learn → How to practice → Done when**.
4. Tick the checkboxes as you finish. Do not move to the next phase until the "Done when" list is true.
5. The plan has **two projects**:
   - **Learning project** (small, dummy, safe to break) to understand Go, queues, Kafka, reliability and monitoring.
   - **Production-ready project** (real, built after) where you use everything together.

> You said: "First learn with a small project, then build the production project." This file follows exactly that.

---

## Table of Contents

- [Part 1: The Big Idea](#part-1-the-big-idea)
- [Part 2: The Roadmap](#part-2-the-roadmap)
  - [Phase 0: Finish Go Basics](#phase-0-finish-go-basics)
  - [Phase 1: PostgreSQL](#phase-1-postgresql)
  - [Phase 2: Learning Project Stage 1 (Go API + PostgreSQL)](#phase-2-learning-project-stage-1-go-api--postgresql)
  - [Phase 3: Learning Project Stage 2 (Queues, Workers, Kafka)](#phase-3-learning-project-stage-2-queues-workers-kafka)
  - [Phase 4: Learning Project Stage 3 (Reliability)](#phase-4-learning-project-stage-3-reliability)
  - [Phase 5: Learning Project Stage 4 (Observability)](#phase-5-learning-project-stage-4-observability)
  - [Phase 6: System Design (runs alongside)](#phase-6-system-design-runs-alongside)
  - [Phase 7: Production-Grade AI](#phase-7-production-grade-ai)
  - [Phase 8: The Production-Ready Project](#phase-8-the-production-ready-project)
  - [Always-On: Linux and Networking](#always-on-linux-and-networking)
- [Part 3: Becoming Hard to Replace at Work](#part-3-becoming-hard-to-replace-at-work)
- [Part 4: What To Do When a New Technology Appears](#part-4-what-to-do-when-a-new-technology-appears)
- [Part 5: Weekly Schedule](#part-5-weekly-schedule)
- [Part 6: Mistakes to Avoid](#part-6-mistakes-to-avoid)
- [Part 7: Progress Tracker](#part-7-progress-tracker)
- [Part 8: Resources](#part-8-resources)

---

# Part 1: The Big Idea

## 1.1 Your current position

You already have a strong base. Most people at your stage do not have RAG, LangGraph, Redis and Docker together.

```mermaid
flowchart LR
    subgraph NOW["What I have now"]
        N1["MERN + TypeScript"]
        N2["Redis, Docker"]
        N3["LangChain, LangGraph, RAG"]
        N4["Socket.IO, JWT, REST"]
        N5["Go (learning now)"]
        N6["Render deployment (basic)"]
    end
    subgraph GAP["What I will add"]
        G1["PostgreSQL"]
        G2["Go backend"]
        G3["Queues: Redis, RabbitMQ, Kafka"]
        G4["Reliability patterns"]
        G5["Observability"]
        G6["System design"]
        G7["Production-grade AI"]
    end
    subgraph GOAL["Who I become"]
        T1["Backend engineer who can own a production system"]
    end
    NOW --> GAP --> GOAL
```

> AWS is intentionally not included, because you said you do not know it in depth. This plan uses Docker, Docker Compose and Render, which you can already use.

## 1.2 What makes a developer "not replaceable"?

Be honest about one thing: **no skill makes you 100% safe**. But some skills make you much harder to replace than others.

AI tools can already write simple CRUD code. They are weak at:

- Deciding **what to build** and **how the pieces fit together**
- Finding why a **production system** is slow or broken
- Making **trade-offs** (speed vs cost vs safety)
- Knowing the **business and the team's history**

So your value comes from **four pillars**:

```mermaid
flowchart TD
    G["Goal: Hard to replace"] --> A["1. Strong fundamentals"]
    G --> B["2. Production thinking"]
    G --> C["3. Ownership at work"]
    G --> D["4. Fast learning"]
    A --> A1["SQL, Go, concurrency, networking"]
    B --> B1["Reliability, monitoring, scaling"]
    C --> C1["Own a service from design to production"]
    D --> D1["New-tech protocol and tiny demos"]
```

| Pillar              | Why it protects you                                            | Where it is in this plan |
| ------------------- | -------------------------------------------------------------- | ------------------------ |
| Fundamentals        | Tools change every year, fundamentals stay for decades         | Phases 0, 1, 2, 6        |
| Production thinking | Anyone can build a demo, few can keep it running               | Phases 3, 4, 5, 8        |
| Ownership           | The person who owns the outcome is the last one a team removes | Part 3                   |
| Fast learning       | You can pick up any new tool in days                           | Part 4                   |

## 1.3 The learning method (use this for EVERY topic)

Do not just watch tutorials. Use this loop:

```mermaid
flowchart LR
    A["1. Learn the concept (1-2 days)"] --> B["2. Build a tiny demo"]
    B --> C["3. Break it on purpose"]
    C --> D["4. Fix it and write notes"]
    D --> E["5. Explain it in simple words"]
    E --> A
```

- **Break it on purpose** is the most important step. Kill the database. Kill the worker. Send bad data. This is how you learn what production feels like.
- **Write notes** in a `notes/` folder in your repo (one markdown file per topic). These become your revision material and your interview answers.
- **Explain it simply**: if you cannot explain it to a friend in 2 minutes, you have not learned it yet.

---

# Part 2: The Roadmap

## 2.1 Master map

```mermaid
flowchart TD
    P0["Phase 0: Finish Go basics"] --> P1["Phase 1: PostgreSQL"]
    P1 --> P2["Phase 2: Learning project stage 1: Go API + PostgreSQL"]
    P2 --> P3["Phase 3: Stage 2: Queues, workers, Kafka"]
    P3 --> P4["Phase 4: Stage 3: Reliability"]
    P4 --> P5["Phase 5: Stage 4: Observability"]
    P5 --> P7["Phase 7: Production-grade AI"]
    P7 --> P8["Phase 8: Production-ready project"]
    P2 -.-> P6["Phase 6: System design, 1 case per week, runs alongside"]
    P6 -.-> P8
    L["Linux and networking, 30 min per week, always"] -.-> P8
    W["Ownership at work, every day"] -.-> P8
```

## 2.2 Timeline

```mermaid
gantt
    title Roadmap (about 8 months, start December 2026)
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    section Foundation
    Phase 0 Go basics            :p0, 2026-12-01, 21d
    Phase 1 PostgreSQL           :p1, after p0, 28d
    section Learning project
    Phase 2 Go API + Postgres    :p2, after p1, 28d
    Phase 3 Queues + Kafka       :p3, after p2, 28d
    Phase 4 Reliability          :p4, after p3, 21d
    Phase 5 Observability        :p5, after p4, 21d
    section Growth
    Phase 6 System design        :p6, after p1, 120d
    Phase 7 Production AI        :p7, after p5, 28d
    section Real project
    Phase 8 Production project   :crit, p8, after p7, 70d
```

> If you have less time per week, stretch the dates. The **order** matters more than the speed.

## 2.3 Priority table

| Priority | Skill             | Why it matters most                                      |
| -------- | ----------------- | -------------------------------------------------------- |
| 1        | PostgreSQL        | Your biggest gap. Almost every company uses SQL          |
| 2        | Go (real project) | You are already learning it and your company wants it    |
| 3        | Queues and Kafka  | Real backends run background and event-driven work       |
| 4        | Reliability       | Production breaks all the time. You must handle it       |
| 5        | Observability     | The person who finds bugs fast is the one the team keeps |
| 6        | System design     | Separates senior developers from code writers            |
| 7        | Production AI     | Builds on your LangChain / LangGraph strength            |

---

## Phase 0: Finish Go Basics

**Time:** 3 weeks (you are already partly here)

### Why

Everything later (API, workers, Kafka client) is written in Go. Weak basics will slow every phase. Go is also very common in infrastructure and backend jobs, so it is a good second language next to TypeScript.

### What to learn

- [ ] Variables, types, constants, `if`, `for`, `switch`
- [ ] Functions and **multiple return values**
- [ ] **Error handling**: `if err != nil`, wrapping errors with `fmt.Errorf("...: %w", err)`, `errors.Is`, `errors.As`
- [ ] Slices, maps, structs, **pointers**
- [ ] Methods and **interfaces** (small interfaces, implicit implementation)
- [ ] Packages and **Go modules** (`go mod init`, `go mod tidy`)
- [ ] `defer`, `panic` and `recover` (know when NOT to use them)
- [ ] Reading and writing JSON (`encoding/json`)
- [ ] Basic testing (`go test`, table-driven tests)

### How to practice

Build a **CLI Todo app** (no web yet):

1. Commands: `add`, `list`, `done`, `delete`
2. Save data in a JSON file
3. Split code into packages (`cmd/`, `internal/todo/`)
4. Write at least 5 table-driven tests

### Common confusion for MERN developers

| In JavaScript        | In Go                                      |
| -------------------- | ------------------------------------------ |
| `try / catch`      | Return `error` and check it              |
| `class`            | `struct` + methods                       |
| `async / await`    | goroutines and channels (comes in Phase 2) |
| `null / undefined` | zero values and `nil`                    |

### Done when

- [ ] You can write a small Go program **without copying** from a tutorial
- [ ] You can explain: slice vs array, pointer vs value, how errors work in Go
- [ ] Your Todo CLI has passing tests

---

## Phase 1: PostgreSQL

**Time:** 4 weeks

### Why

Your resume shows MongoDB and Pinecone but no SQL database. Most companies run PostgreSQL or MySQL. Many interviews test SQL. It is also the base for later phases (transactions, queues, idempotency).

### What to learn

**Week 1: Basics**

- [ ] Run PostgreSQL with Docker
- [ ] Tables, data types, primary keys, foreign keys
- [ ] `SELECT`, `INSERT`, `UPDATE`, `DELETE`
- [ ] `WHERE`, `ORDER BY`, `LIMIT`, `GROUP BY`, `HAVING`

**Week 2: Relations**

- [ ] `INNER JOIN`, `LEFT JOIN`
- [ ] One-to-many and many-to-many design
- [ ] Constraints: `NOT NULL`, `UNIQUE`, `CHECK`
- [ ] Normalization (simple level)

**Week 3: Performance**

- [ ] **Indexes** (B-tree), when they help and when they do not
- [ ] `EXPLAIN ANALYZE` (read the output)
- [ ] The **N+1 query problem**
- [ ] Pagination: `OFFSET` vs keyset pagination

**Week 4: Safety**

- [ ] **Transactions** (`BEGIN`, `COMMIT`, `ROLLBACK`)
- [ ] ACID in simple words
- [ ] Isolation levels (read committed vs serializable, basic idea)
- [ ] Locking basics (`SELECT ... FOR UPDATE`)
- [ ] Migrations with `golang-migrate`
- [ ] Connection pooling (why it is needed)

### How to practice

1. Design an **e-commerce schema**: `users`, `products`, `orders`, `order_items`, `payments`.
2. Insert 100,000 fake rows (use a script or `generate_series`).
3. Write 20 queries (top customers, revenue per day, orders without payment, etc.).
4. Run a slow query, read `EXPLAIN ANALYZE`, **add an index**, run it again and compare.
5. **Transaction experiment:** open two `psql` windows. Update the same row in both and watch the lock.

### Done when

- [ ] You can explain why a query is slow using `EXPLAIN ANALYZE`
- [ ] You can design a schema for a new feature without help
- [ ] You can explain what a transaction protects you from
- [ ] You understand why MongoDB is not always the answer

---

## Phase 2: Learning Project Stage 1 (Go API + PostgreSQL)

**Time:** 4 weeks

### The learning project (used in Phases 2 to 5)

**Name:** `orders-lab`
**What it is:** A small order system. It is a **dummy project**. It is not meant to be pretty or real. Its only goal is to teach you how backend systems work.

This is the final shape of the project after Phase 5. You will build it **stage by stage**, not all at once.

```mermaid
flowchart LR
    C["Client (curl / Postman)"] --> API["Go API"]
    API --> PG[("PostgreSQL")]
    API --> R[("Redis cache")]
    API --> Q{{"Queue: Redis, then RabbitMQ, then Kafka"}}
    Q --> W["Go Worker"]
    W --> PG
    W --> F["Fake payment service (fails randomly)"]
    W -.-> DLQ["Dead letter queue"]
    API -.-> OBS["Logs, metrics, traces"]
    W -.-> OBS
    OBS --> PR["Prometheus"] --> GR["Grafana"]
```

### Stages of the learning project

| Stage | Phase   | What you add                                      | Main lesson                    |
| ----- | ------- | ------------------------------------------------- | ------------------------------ |
| 1     | Phase 2 | Go REST API + PostgreSQL                          | How a Go backend is structured |
| 2     | Phase 3 | Queue + worker (Redis, then RabbitMQ, then Kafka) | Async work and messaging       |
| 3     | Phase 4 | Retries, idempotency, DLQ, graceful shutdown      | Surviving failures             |
| 4     | Phase 5 | Logs, metrics, tracing, load test                 | Seeing inside a running system |

### Why Stage 1

You need a solid Go web service before adding queues. This stage turns your Go basics into real backend skills.

### What to learn

- [ ] `net/http` and the Go 1.22+ router (`mux.HandleFunc("GET /orders/{id}", ...)`)
- [ ] JSON request and response handling, input validation
- [ ] **Middleware**: logging, panic recovery, authentication (JWT)
- [ ] Project structure: `cmd/api`, `internal/handler`, `internal/service`, `internal/repository`
- [ ] Database access with `pgx` (and `pgxpool`)
- [ ] **Config from environment variables** (no hard-coded secrets)
- [ ] **`context.Context`**: timeouts and cancellation (very important in Go)
- [ ] **Goroutines, channels, `sync.WaitGroup`, `sync.Mutex`**
- [ ] The **race detector**: `go test -race`
- [ ] Table-driven tests, and testing handlers with `httptest`
- [ ] Multi-stage `Dockerfile` for Go (small final image)
- [ ] `docker-compose.yml` for API + PostgreSQL + Redis

### Build steps (in order)

1. **Setup:** repo, Go module, Docker Compose with PostgreSQL.
2. **Migrations:** create `orders` and `order_items` tables.
3. **Endpoints:**
   - `POST /orders` creates an order
   - `GET /orders/{id}` reads one order
   - `GET /orders` lists orders (with keyset pagination)
4. **Middleware:** request logging, panic recovery, JWT auth.
5. **Context:** pass a context with a 2-second timeout to every database call.
6. **Redis cache:** cache `GET /orders/{id}` (cache-aside pattern, TTL 60 seconds).
7. **Concurrency exercise:** write a small endpoint that fetches 3 things in parallel with goroutines and merges the result.
8. **Tests:** at least 10 tests. Run them with `-race`.
9. **Dockerize:** multi-stage Dockerfile, run everything with `docker compose up`.

### Break it on purpose

- Make a database query sleep for 5 seconds. Does your timeout work?
- Stop Redis. Does the API still work (falls back to the database)?
- Send 1,000 requests at the same time. Do you leak goroutines?

### Done when

- [ ] `docker compose up` starts the whole stack
- [ ] All endpoints work with auth
- [ ] Tests pass with `go test -race ./...`
- [ ] You can explain what `context` does and why every call needs a timeout
- [ ] You can explain the difference between a goroutine and an OS thread (simple version)

---

## Phase 3: Learning Project Stage 2 (Queues, Workers, Kafka)

**Time:** 4 weeks

### Why

Real systems do slow work in the background: sending emails, charging payments, processing files, generating AI embeddings. If the API does this work directly, it becomes slow and fragile. **Queues** solve this. Kafka is also asked about in many backend interviews.

### The core idea

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Go API
    participant D as PostgreSQL
    participant Q as Queue
    participant W as Worker
    participant P as Fake Payment
    C->>A: POST /orders with Idempotency-Key
    A->>D: Save order, status = PENDING
    A->>Q: Publish order.created
    A-->>C: 202 Accepted and order id
    Q->>W: Deliver message
    W->>P: Charge
    alt Payment OK
        P-->>W: success
        W->>D: status = PAID
        W->>Q: ack
    else Payment fails
        P-->>W: error
        W->>Q: retry with backoff, max 3 times
        Note over W,Q: After 3 failures the message goes to the Dead Letter Queue
    end
```

The user gets a fast answer (`202 Accepted`). The slow work happens in the background.

### Learn in 3 sub-steps (small to big)

#### Step 3a: Simple queue with Redis (1 week)

- [ ] What is a producer, consumer, message, ack
- [ ] Use a **Redis List** (`LPUSH` / `BRPOP`) or **Redis Streams**
- [ ] Build a **worker pool** in Go: N goroutines reading from the queue
- [ ] Wire it: `POST /orders` pushes a job, worker updates the order status

**Why start here:** Redis is already known to you. You learn the queue idea without new infrastructure.

#### Step 3b: RabbitMQ (1 week)

- [ ] Exchange, queue, binding, routing key
- [ ] **Ack / Nack**, and what happens if a worker crashes mid-message
- [ ] **Prefetch** (how many messages a worker takes at once)
- [ ] **Dead Letter Queue (DLQ)**
- [ ] Replace the Redis queue in `orders-lab` with RabbitMQ

**Why:** RabbitMQ teaches the classic "task queue" model clearly.

#### Step 3c: Kafka (2 weeks)

Kafka is different. It is a **log**, not just a queue.

```mermaid
flowchart LR
    PR["Producer"] --> P0["Partition 0"]
    PR --> P1["Partition 1"]
    PR --> P2["Partition 2"]
    subgraph CG["Consumer group: order-workers"]
        C1["Consumer 1"]
        C2["Consumer 2"]
    end
    P0 --> C1
    P1 --> C1
    P2 --> C2
```

- [ ] **Topic, partition, offset, consumer group**
- [ ] Messages with the **same key** go to the same partition (this gives **ordering**)
- [ ] Messages are **not deleted** after reading (you can replay)
- [ ] **At-least-once delivery** and why consumers must be **idempotent**
- [ ] Commit offsets **after** processing, not before
- [ ] Run Kafka locally with Docker Compose (KRaft mode, no ZooKeeper)
- [ ] Use a Go client (`franz-go` or `segmentio/kafka-go`)

**Experiments (do all of them):**

1. Start 1 consumer, then start a 2nd. Watch partitions rebalance.
2. Kill a consumer mid-processing. What happens to the message?
3. Produce 1,000 messages with the same key. Are they in order?
4. Reset the offset and replay old messages.

### Redis vs RabbitMQ vs Kafka (know this table)

|                    | Redis (list/stream)    | RabbitMQ                     | Kafka                              |
| ------------------ | ---------------------- | ---------------------------- | ---------------------------------- |
| Best for           | Simple, small jobs     | Task queues, routing         | Event streams, high volume, replay |
| Message after read | Removed (list)         | Removed after ack            | Kept (log)                         |
| Ordering           | Single queue only      | Per queue                    | Per partition                      |
| Complexity         | Low                    | Medium                       | High                               |
| Use when           | You already have Redis | Background jobs with retries | Many consumers, replay, analytics  |

> **Rule:** Do not use Kafka for everything. A good engineer picks the **simplest tool that works**.

### Done when

- [ ] `orders-lab` processes orders in the background through a queue
- [ ] You can explain Redis vs RabbitMQ vs Kafka and when to choose each
- [ ] You can explain partitions, consumer groups and offsets without notes
- [ ] You tested a crashing worker and know what happens to the message

---

## Phase 4: Learning Project Stage 3 (Reliability)

**Time:** 3 weeks

### Why

This is where juniors and seniors differ. Everything fails in production: networks, databases, third-party APIs. A reliable system **expects failure**. The person who builds reliable systems is very hard to replace.

### What to learn

| Topic                                   | Simple explanation                                        | What you build                                      |
| --------------------------------------- | --------------------------------------------------------- | --------------------------------------------------- |
| **Timeouts**                      | Never wait forever                                        | Timeout on every DB, HTTP and queue call            |
| **Retries with backoff + jitter** | Try again, but wait longer each time (and add randomness) | Worker retries payment 3 times                      |
| **Idempotency**                   | Doing the same request twice has the same result as once  | `Idempotency-Key` header, unique constraint in DB |
| **Rate limiting**                 | Protect your service from too many requests               | Token bucket limiter in Go (use Redis)              |
| **Circuit breaker**               | Stop calling a broken service for a while                 | Wrap the fake payment service                       |
| **Graceful shutdown**             | Finish current work before the process stops              | `signal.NotifyContext`, `server.Shutdown`       |
| **Health checks**                 | Tell the platform "I'm alive / I'm ready"                 | `/healthz` and `/readyz` endpoints              |
| **Dead letter queue**             | Park messages that keep failing                           | Failed messages go to DLQ, not lost                 |
| **Outbox pattern** (advanced)     | Save the event in the same DB transaction as the data     | `outbox` table + relay process                    |

### Order status flow to implement

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> PROCESSING: worker picks message
    PROCESSING --> PAID: payment ok
    PROCESSING --> RETRYING: payment failed
    RETRYING --> PROCESSING: wait with backoff
    RETRYING --> FAILED: max retries reached
    PAID --> [*]
    FAILED --> [*]
```

### Chaos tests (this is the real learning)

Write down what you **expect**, then test:

1. Kill the worker in the middle of a message. **Expected:** message is processed again, no duplicate charge.
2. Send the same `POST /orders` 10 times with the same key. **Expected:** only 1 order created.
3. Stop PostgreSQL for 30 seconds, then start it. **Expected:** API returns errors, then recovers by itself.
4. Make the payment service fail 100% of the time. **Expected:** circuit opens, orders go to DLQ, API stays fast.
5. Press `Ctrl+C` during a request. **Expected:** request finishes, then the process exits.

### Done when

- [ ] All 5 chaos tests behave as expected (and are written as tests or scripts)
- [ ] You can explain idempotency with a real example
- [ ] You can explain why "at-least-once" delivery needs idempotent consumers
- [ ] Your service shuts down gracefully

---

## Phase 5: Learning Project Stage 4 (Observability)

**Time:** 3 weeks

### Why

When something breaks at 2 AM, someone must find out **why** quickly. The engineer who can look at a dashboard and say "the database connection pool is full" is valuable. Without observability you are guessing.

### The three pillars

| Pillar            | Question it answers                        | Tool                                |
| ----------------- | ------------------------------------------ | ----------------------------------- |
| **Logs**    | What happened?                             | `log/slog` (structured JSON logs) |
| **Metrics** | How is the system doing overall?           | Prometheus + Grafana                |
| **Traces**  | Where did this one request spend its time? | OpenTelemetry (+ Jaeger or Tempo)   |

### What to learn and build

- [ ] **Structured logging** with `slog`: JSON logs with `request_id`, `order_id`, `level`
- [ ] **Correlation ID:** same ID flows from API to queue to worker
- [ ] **RED metrics** for every service:
  - **R**ate (requests per second)
  - **E**rrors (error percentage)
  - **D**uration (latency, p50 / p95 / p99)
- [ ] Add a `/metrics` endpoint (Prometheus client for Go)
- [ ] Queue metrics: queue depth, processing time, retry count, DLQ count
- [ ] Build a **Grafana dashboard** with all of the above
- [ ] **OpenTelemetry tracing** across API → queue → worker
- [ ] **`pprof`**: find a CPU or memory problem in Go
- [ ] **Load test** with `k6` (or `vegeta` / `hey`)

### Practice exercise: "Why is it slow?"

1. Run a load test with 200 users.
2. Open Grafana. Find the slowest part.
3. Fix it (index, cache, bigger pool, fewer queries).
4. Run the load test again and **prove** the improvement with numbers.
5. Write the story in `notes/performance-investigation.md`.

### Done when

- [ ] You have a Grafana dashboard you can explain
- [ ] You can follow one request across services using a trace
- [ ] You solved at least one real bottleneck using data, not guessing
- [ ] You can explain p95 vs average latency

> **Learning project is now complete.** Archive it, keep the notes, and move on. You do not need to polish it.

---

## Phase 6: System Design (runs alongside)

**Time:** 1 case per week, from Phase 2 until Phase 7 (about 20 weeks, ~1 hour per week)

### Why

System design is how companies decide who is senior. It also teaches you to **choose** technologies instead of just using them. This skill does not expire when tools change.

### Core topics

- [ ] Load balancing and horizontal scaling
- [ ] Caching strategies: cache-aside, write-through, TTL, **cache invalidation**
- [ ] Database scaling: indexes, read replicas, partitioning, sharding (basic idea)
- [ ] Consistency: strong vs eventual, CAP theorem (simple version)
- [ ] Sync vs async communication
- [ ] Monolith vs microservices (when each is right)
- [ ] Back-of-envelope estimation (requests per second, storage size)

### Weekly cases (do one per week)

1. URL shortener
2. Rate limiter
3. Notification system (email / push)
4. Chat system (you know Socket.IO, so this will be easy)
5. File upload and processing pipeline
6. News feed
7. Search autocomplete
8. Job scheduler
9. RAG / document Q&A platform (this one is your strength)
10. Payment system (idempotency, reliability)

### How to do one case (45 minutes)

1. Write requirements (functional and non-functional).
2. Estimate scale (users, requests per second, storage).
3. Draw the design (use Mermaid in your notes).
4. List **trade-offs** (why this database, why this queue).
5. Compare with a solution from a book or video and write what you missed.

Save each case in `design-notes/<name>.md` with a diagram.

### Done when

- [ ] You completed at least 10 cases
- [ ] You can design a new system on paper in 45 minutes
- [ ] You can defend your choices with trade-offs, not just "because it is popular"

---

## Phase 7: Production-Grade AI

**Time:** 4 weeks

### Why

You already know LangChain, LangGraph, RAG and vector search. That is rare. The next level is making AI **reliable, measurable and affordable**. Many people can build an AI demo. Very few can run AI in production. This turns your biggest strength into your strongest protection.

### What to learn

**Week 1: Evaluation (the most important)**

- [ ] Create a **golden dataset**: 30 to 50 questions with correct answers and source documents
- [ ] Measure **retrieval quality** (did we find the right chunk?)
- [ ] Measure **answer quality** (correct, grounded, not made up)
- [ ] Run the evaluation automatically after every change
- [ ] Understand the limits of "LLM as a judge" (use it carefully, check samples by hand)

**Week 2: Cost and speed**

- [ ] Track **tokens, cost and latency** for every request
- [ ] Caching: exact cache in Redis, prompt caching, semantic cache (idea)
- [ ] Choose the right model size for each task (small model for easy tasks)
- [ ] **Streaming** responses to the user

**Week 3: Reliability for AI**

- [ ] Timeouts, retries and **fallback model** when a provider fails
- [ ] Rate-limit handling from LLM providers
- [ ] **Structured output** validation (reject bad JSON from the model)
- [ ] Guardrails: input limits, **prompt injection** basics, never trust model output blindly
- [ ] Do not send secrets or private data to models without thinking

**Week 4: Agents with LangGraph**

- [ ] Stateful graphs, **checkpointing** (save and resume)
- [ ] Human-in-the-loop approval step
- [ ] Tool calling with strict schemas and permission checks
- [ ] Limit agent steps (stop infinite loops)

### How to practice

Upgrade your **Doramon AI** project:

1. Add an `eval/` folder with the golden dataset and a script.
2. Add a cost and latency dashboard (reuse your Prometheus + Grafana skills).
3. Add a fallback from one model to another.
4. Write `notes/ai-in-production.md` with before and after numbers.

### Done when

- [ ] You have a number for "how good is my RAG" (not just "it feels good")
- [ ] You know the cost of one request
- [ ] Your AI feature survives a provider outage

---

## Phase 8: The Production-Ready Project

**Time:** 10 weeks

### Why

Now you combine everything in **one real project** that you can show to employers. This is the project that goes on your resume and in interviews.

### Project: DataNest Pro (v2 of your DataNest AI)

A multi-user AI knowledge platform. Users upload documents, and the system processes them in the background and lets users chat with them.

```mermaid
flowchart TB
    U["React frontend"] --> GW["Go API Gateway: auth, rate limit"]
    GW --> PG[("PostgreSQL + pgvector")]
    GW --> RD[("Redis: cache + rate limit")]
    GW --> K{{"Kafka: documents.uploaded"}}
    K --> ING["Go Ingestion Worker: parse, chunk, embed"]
    ING --> PG
    ING --> VOL["File storage (local volume)"]
    GW --> CH["Chat Service: Node + TypeScript + LangGraph"]
    CH --> PG
    CH --> LLM["LLM providers: Mistral and Gemini"]
    CH --> RD
    subgraph OBS["Observability"]
        PR["Prometheus"] --> GR["Grafana"]
        OT["OpenTelemetry traces"]
    end
    GW -.-> OBS
    ING -.-> OBS
    CH -.-> OBS
```

### Why this design

| Choice                                 | Reason                                                                                     |
| -------------------------------------- | ------------------------------------------------------------------------------------------ |
| Go for gateway and ingestion           | Practices Go where it is strongest (concurrency, speed)                                    |
| Node + TypeScript + LangGraph for chat | Uses what you already know best for the AI part                                            |
| PostgreSQL + pgvector                  | Practices SQL, and keeps vectors next to normal data (you can still compare with Pinecone) |
| Kafka for uploads                      | Real use case: many documents, background processing, replay if embedding fails            |
| Redis                                  | Cache and rate limiting                                                                    |
| Prometheus + Grafana + OpenTelemetry   | Everything from Phase 5                                                                    |

### Milestones

| #  | Milestone          | What you build                                                                        | Skills used |
| -- | ------------------ | ------------------------------------------------------------------------------------- | ----------- |
| M1 | Foundation         | Repo, Docker Compose, PostgreSQL schema, migrations, CI (GitHub Actions: lint + test) | Phase 1, 2  |
| M2 | Auth and API       | Go gateway: register, login (JWT), upload endpoint, rate limiting                     | Phase 2, 4  |
| M3 | Ingestion pipeline | Kafka topic, Go worker: parse, chunk, embed, store                                    | Phase 3     |
| M4 | Chat service       | LangGraph agent, retrieval from pgvector, streaming answers                           | Phase 7     |
| M5 | Reliability        | Retries, idempotent ingestion, DLQ, graceful shutdown, health checks                  | Phase 4     |
| M6 | Observability      | Logs, metrics, traces, Grafana dashboard, AI cost dashboard                           | Phase 5, 7  |
| M7 | Quality            | Integration tests, RAG evaluation set, load test results                              | Phase 5, 7  |
| M8 | Ship               | Deploy on Render (or any Docker host), write README, diagrams, runbook                | All         |

### Production-ready checklist

Your project is "production-ready" only when **all** of these are true:

**Code and tests**

- [ ] Unit tests and integration tests (use `testcontainers` or Docker Compose)
- [ ] CI runs lint, tests and build on every push
- [ ] No secrets in the repo (use environment variables)

**Reliability**

- [ ] Timeouts on every external call
- [ ] Retries with backoff and a DLQ
- [ ] Idempotent consumers
- [ ] Graceful shutdown in every service
- [ ] `/healthz` and `/readyz` in every service
- [ ] Database migrations run safely

**Security**

- [ ] Passwords hashed (bcrypt or argon2)
- [ ] JWT expiry and refresh handled
- [ ] Input validation and file-type / file-size limits on uploads
- [ ] Rate limiting per user
- [ ] Users can only see their own documents (test this!)

**Observability**

- [ ] Structured logs with request IDs
- [ ] RED metrics and a Grafana dashboard
- [ ] Traces across services
- [ ] AI cost and latency tracked

**Documentation (this is what impresses interviewers)**

- [ ] `README.md` with architecture diagram and how to run in one command
- [ ] `docs/decisions.md`: why you chose each technology and what you rejected
- [ ] `docs/runbook.md`: "if X breaks, check Y"
- [ ] A load test report with real numbers

> Optional challenge: run the services on a local Kubernetes cluster (`kind` or `minikube`). You already have Kubernetes experience from your Cloud IDE project, so this is a good way to show it again.

### Done when

- [ ] Someone else can clone the repo and run it with one command
- [ ] You can explain **every design decision** and its trade-off
- [ ] You can tell the story: "Here is a failure I tested, and here is how the system survived"

---

## Always-On: Linux and Networking

**Time:** 30 minutes per week, never stops

### Why

These skills never expire. When a tool fails or a new tool appears, Linux and networking knowledge helps you debug anything.

### Learn gradually

- [ ] Commands: `ls`, `cat`, `grep`, `tail -f`, `ps`, `top`, `kill`, `curl`, `ss` (or `netstat`)
- [ ] File permissions, environment variables, processes, signals (`SIGTERM` vs `SIGKILL`)
- [ ] How HTTP works: methods, status codes, headers, keep-alive
- [ ] TCP vs UDP, ports, DNS (`dig`), TLS in simple words
- [ ] Reverse proxy basics (you already used Nginx)

### Mini practice

- Debug "why can't service A reach service B?" inside Docker Compose using `curl`, `docker exec` and `docker network inspect`.
- Read your own service's logs with `docker logs -f` and `grep`.

---

# Part 3: Becoming Hard to Replace at Work

Skills alone are not enough. These **habits** at your company matter as much as the roadmap.

| Habit                             | What to do                                             | Why it protects you                              |
| --------------------------------- | ------------------------------------------------------ | ------------------------------------------------ |
| **Own a service**           | Ask to own one service end to end (code, deploy, bugs) | Owners are the last to be replaced               |
| **Understand the business** | Ask "why does the company need this feature?"          | You solve problems, not just tickets             |
| **Write things down**       | Short design docs before big work                      | Shows senior thinking, helps the team            |
| **Fix the hard bugs**       | Volunteer for production issues                        | Everyone remembers who saved the day             |
| **Share knowledge**         | Explain things to teammates, write small guides        | You become the person people ask                 |
| **Reduce risk**             | Add monitoring, tests, alerts to old code              | Managers value stability                         |
| **Use AI tools well**       | Use AI to go faster, but check every line              | AI-skilled engineers are more valuable, not less |
| **Communicate early**       | Tell your team about risks and delays early            | Trust is a big part of job security              |

> Practical start: pick **one small improvement** per month at work (add a metric, fix a flaky test, document an API) and tell your team about it.

---

# Part 4: What To Do When a New Technology Appears

You cannot learn every new tool. Instead, use a **fixed process**. This is how you stay relevant without burning out.

```mermaid
flowchart TD
    N["New technology appears"] --> Q1{"Does it solve a problem I or my team really have?"}
    Q1 -- No --> S["Write 3 lines in my notes and move on"]
    Q1 -- Yes --> L["Learn the core idea in 1 day: what problem, how it works"]
    L --> D["Build a 2-hour tiny demo"]
    D --> CMP["Compare with what I already know"]
    CMP --> Q2{"Is it clearly better for our case?"}
    Q2 -- No --> S
    Q2 -- Yes --> PR["Propose a small trial at work"]
```

**Why this works:** most new tools are new wrappers around old ideas (queues, caches, databases, networks). If your fundamentals are strong, a new tool takes **days**, not months.

Keep a file `tech-radar.md` with four sections: **Using**, **Trying**, **Watching**, **Ignoring**. Update it once a month.

---

# Part 5: Weekly Schedule

Assuming you work full time. Adjust the hours to your life.

| Day             | Time                     | Activity                                                   |
| --------------- | ------------------------ | ---------------------------------------------------------- |
| Mon to Thu      | 1.5 hours                | Phase work (learn, then build)                             |
| Friday          | 1 hour                   | System design case or notes and revision                   |
| Saturday        | 4 hours                  | Deep project work (the hard part of the stage)             |
| Sunday          | 1 hour                   | Review the week, plan next week, 30 min Linux / networking |
| **Total** | **about 12 hours** |                                                            |

**Weekly review questions (write answers in your notes):**

1. What did I finish?
2. What did I break on purpose, and what did I learn?
3. What confused me? (Search or ask for help on this next week)
4. What is my plan for the next 7 days?

---

# Part 6: Mistakes to Avoid

| Mistake                                          | Better way                                                     |
| ------------------------------------------------ | -------------------------------------------------------------- |
| Watching tutorials for weeks without building    | Build a tiny demo after every concept                          |
| Jumping to the production project too early      | Finish the learning project first (you planned this correctly) |
| Learning 5 new tools at once                     | One phase at a time                                            |
| Using Kafka / microservices "because it is cool" | Use the simplest tool that solves the problem                  |
| Skipping tests and docs                          | These are what make a project look professional                |
| Never breaking things                            | Chaos tests are the fastest way to learn                       |
| Copying AI-generated code you do not understand  | Use AI to speed up, but you must be able to explain every line |
| Comparing yourself with others                   | Compare yourself with last month's version of you              |
| Only learning technology, ignoring people skills | Communication and ownership decide job security                |

---

# Part 7: Progress Tracker

Copy this into your notes and tick as you go.

### Foundation

- [ ] Phase 0: Go basics done, Todo CLI with tests
- [ ] Phase 1: PostgreSQL done, can read `EXPLAIN ANALYZE`

### Learning project (`orders-lab`)

- [ ] Phase 2: Go API + PostgreSQL + Redis cache + tests + Docker
- [ ] Phase 3a: Redis queue and worker pool
- [ ] Phase 3b: RabbitMQ with ack and DLQ
- [ ] Phase 3c: Kafka with consumer groups (4 experiments done)
- [ ] Phase 4: Retries, idempotency, circuit breaker, graceful shutdown, 5 chaos tests
- [ ] Phase 5: Logs, metrics, traces, Grafana dashboard, load test, performance story

### Growth

- [ ] Phase 6: 10 system design cases written
- [ ] Phase 7: RAG evaluation set, cost tracking, fallback model, LangGraph checkpoints

### Real project

- [ ] M1 Foundation
- [ ] M2 Auth and API
- [ ] M3 Ingestion pipeline
- [ ] M4 Chat service
- [ ] M5 Reliability
- [ ] M6 Observability
- [ ] M7 Quality
- [ ] M8 Ship (deployed, README, runbook, load test report)

### Always-on

- [ ] Linux and networking: 30 min per week for 8 months
- [ ] One work improvement per month
- [ ] `tech-radar.md` updated monthly

---

# Part 8: Resources

Use **one main resource per topic**. Do not collect ten.

| Topic          | Resource                                                                                      |
| -------------- | --------------------------------------------------------------------------------------------- |
| Go basics      | *A Tour of Go*, *Go by Example*                                                           |
| Go web backend | *Let's Go* and *Let's Go Further* by Alex Edwards                                         |
| Go style       | *Effective Go* (official), Go Code Review Comments                                          |
| PostgreSQL     | PostgreSQL official tutorial, pgexercises.com, *Use The Index, Luke* (indexing)             |
| Queues         | RabbitMQ official tutorials, Kafka official docs and quickstart                               |
| System design  | *Designing Data-Intensive Applications* by Martin Kleppmann (read selected chapters slowly) |
| Reliability    | Google *SRE Book* (free online), selected chapters                                          |
| Observability  | Prometheus docs, Grafana docs, OpenTelemetry docs                                             |
| Load testing   | k6 documentation                                                                              |
| AI evaluation  | LangSmith or LangGraph docs on evaluation and persistence                                     |

---

## Final Words

You do not need to know everything. You need to be the person who:

1. **Understands the fundamentals** deeply,
2. **Builds systems that keep working** when things fail,
3. **Owns the outcome** at work, and
4. **Learns new tools quickly** using a fixed process.

Start with Phase 0 today. One step at a time.

**Next action (today):** Finish your current Go tutorial project, then write 5 lines in `notes/go-basics.md` explaining errors, interfaces and pointers in your own words.
