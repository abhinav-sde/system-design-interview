Step 1 → Clarify Functional Requirements

👉 Goal: Understand what to build

What You Should Do

Ask use cases

Identify core features

Identify optional features

Clarify scope (very important)

Example Questions

Who are the users?

What actions can users perform?

What is MVP vs nice-to-have?

Any constraints?

Output of Step 1

✔ Feature list
✔ Scope boundaries
✔ User workflows

⭐ Step 2 → Define Non-Functional Requirements

👉 Goal: Define quality expectations

This is where many candidates fail.

Things to Discuss
Performance

Latency

Throughput

Scalability

Expected user growth

Peak traffic

Availability

Uptime requirement

Disaster recovery

Consistency

Strong vs eventual

Security

Authentication

Data protection

Reliability

Fault tolerance

Data durability

Output of Step 2

✔ Performance targets
✔ Reliability goals
✔ Scaling expectations

⭐ Step 3 → Estimate Scale (Very Important ⭐)

👉 This separates average vs strong candidates

You convert NFR into numbers.

Estimate Things Like

Number of users

Requests per second

Storage size

Data growth rate

Bandwidth requirement

Example
100M DAU
Each user → 10 requests/day
Total requests → 1B/day
≈ 12K requests/sec

Output of Step 3

✔ Load estimation
✔ Storage estimation
✔ Network estimation

This step helps justify architecture decisions later.

⭐ Step 4 → High Level Design (HLD)

👉 Goal: Show system architecture

What You Design

Services / components

Data flow

External integrations

Distributed system strategy

Typical HLD Components

✔ Load balancer
✔ API gateway
✔ Microservices
✔ Database
✔ Cache
✔ Messaging queue
✔ CDN
✔ Monitoring

Output of Step 4

✔ Architecture diagram
✔ Component interaction
✔ Data flow

⭐ Step 5 → Deep Dive Low Level Design (LLD)

👉 Goal: Show implementation-level thinking

Things You Should Cover
API Design

Endpoint naming

Request/response schema

Versioning

Database Design

Schema design

Indexing

Partitioning

Code-Level Design

Classes

Modules

Design patterns

Error handling

Technology Choice

SQL vs NoSQL

Language/framework

Caching tech

Output of Step 5

✔ Detailed technical blueprint
✔ Developer-ready design

⭐ Step 6 → Discuss Tradeoffs

👉 This step differentiates senior engineers from mid-level engineers.

Examples

SQL vs NoSQL

Strong consistency vs availability

Cache freshness vs performance

Monolith vs microservices