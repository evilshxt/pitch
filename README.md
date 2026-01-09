# Campusale  
### A Security-First, Escrow-Native Marketplace Infrastructure for Students

---

## Executive Summary

**Campusale is not just a marketplace — it is a transaction security system.**

Most student marketplaces rely on informal trust, client-side logic, and direct payments.  
Campusale replaces all of that with **backend-enforced trust, escrow guarantees, and financial correctness**.

We built Campusale as if:
- Every user could be malicious  
- Every request could be forged  
- Every payment could be replayed  
- Every race condition *will* be exploited  

That assumption drives every architectural decision.

---

## Multi-Database Strategy (Cost, Performance & Security)

Campusale uses a **deliberate hybrid database architecture** — not for complexity, but for **cost efficiency, isolation, and correctness**.

### Database Breakdown

| Data Type | Technology | Reason |
|---------|------------|-------|
| Authentication | Firebase Auth | Battle-tested identity & JWT issuance |
| Public Data (Products) | Firestore | Real-time reads at low cost |
| Financial Data (Wallets, Escrow, Orders) | MongoDB Atlas (Cluster 1) | ACID transactions & ledger correctness |
| Messaging & Chat | MongoDB Atlas (Cluster 2) | Data isolation & blast-radius reduction |
| Caching & Rate Limits | Redis | Speed, TTLs, and infrastructure cost reduction |

### High-Level Data Architecture

```mermaid
flowchart LR
    Client --> API

    API -->|JWT Auth| FA[Firebase Auth]
    API -->|Public Reads| FS[Firestore]
    API -->|Financial Transactions| M1[MongoDB Cluster 1<br/>Wallets · Orders · Escrow]
    API -->|Messaging| M2[MongoDB Cluster 2<br/>Chat & Messages]
    API -->|Caching / Rate Limits| R[Redis]

    M1 -.->|Mirror Non-Sensitive Data| FS

```

### Why This Matters

-   Financial data **never touches Firestore**
    
-   Messaging data is isolated from transaction data
    
-   Redis reduces database load and cost
    
-   MongoDB transactions guarantee **atomic financial correctness**
    
-   Clients never access databases directly — **all access is mediated by backend APIs**, protected by CORS policies and per-request token validation
    

This architecture is **cheaper at scale** and **safer under attack**.

----------

## The Core Problem (Technical View)

Most student marketplaces fail due to:

-   Client-side trusted writes
    
-   No escrow or weak “hold” logic
    
-   No atomicity between order creation and payment
    
-   Weak webhook validation
    
-   No double-spend protection
    
-   Wallet race conditions
    

These are not UX issues — they are **system design failures**.

----------

## Campusale’s Core Insight

> **If money moves, state must be atomic, verifiable, and irreversible.**

Campusale enforces this at the **database and transaction layer**, not the UI.

----------

## High-Level System Architecture

```mermaid
flowchart TD
    Client[Client Web / Mobile] -->|JWT| API[API Gateway]

    API --> Auth[Auth Middleware<br/>Firebase Token Verification]
    Auth --> Logic[Business Logic Layer<br/>RBAC · Ownership · State Validation]

    Logic --> Tx[MongoDB Transactions<br/>Wallets · Orders · Escrow]
    Logic --> Cache[Redis<br/>Cache · Rate Limits]
    Logic --> FS[Firestore<br/>Public Catalog]

    Paystack[Paystack Webhooks] -->|HMAC Verified| Logic

```

🔥 The client **never mutates financial or order state**.

----------

## Zero-Trust Architecture

### Firebase Is Not Trusted

Firebase is used only for:

-   Authentication
    
-   Real-time UI updates
    
-   Public catalog reads
    

All sensitive operations are:

-   Blocked by Firestore security rules
    
-   Executed exclusively via backend APIs
    
-   Protected by role-based access control and ownership checks
    

This prevents:

-   Forged clients
    
-   Modified applications
    
-   Direct database abuse
    

----------

## Wallet System (Ledger-Based Design)

Each user has a wallet with **explicit balance partitions**:

```ts
{
  totalBalance,
  reservedBalance,
  frozenBalance,
  availableBalance
}

```

### Wallet Invariant

```
availableBalance = totalBalance - reservedBalance - frozenBalance

```

This invariant is:

-   Enforced server-side
    
-   Mutated only inside MongoDB transactions
    
-   Never derived from client input
    

----------

## Order Lifecycle (State Machine)

Orders follow a **strict, forward-only state machine**:

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PAYMENT_RESERVED
    PAYMENT_RESERVED --> IN_ESCROW
    IN_ESCROW --> DELIVERED
    DELIVERED --> RELEASED
    RELEASED --> [*]

    CREATED --> CANCELLED
    PAYMENT_RESERVED --> CANCELLED

```

Rules enforced:

-   No skipped states
    
-   No backward transitions
    
-   Role-based transitions only
    
-   Ownership checks on every operation
    

This prevents order manipulation and payout abuse.

----------

## Atomic Order Creation (Critical Path)

When a buyer places an order, **wallet reservation, order creation, and escrow creation occur inside a single transaction**.

```mermaid
sequenceDiagram
    participant U as Buyer
    participant API as API Gateway
    participant DB as MongoDB Transaction
    participant W as Wallet
    participant O as Order
    participant E as Escrow

    U->>API: Place Order
    API->>DB: Start Transaction
    DB->>W: Check availableBalance
    W-->>DB: Balance OK
    DB->>W: Reserve Funds
    DB->>O: Create Order
    DB->>E: Create Escrow
    DB-->>API: Commit Transaction
    API-->>U: Order Confirmed

```

### Guarantees

-   No double spending
    
-   No partial failures
    
-   No orphaned orders
    
-   No missing escrow records
    

Either **everything commits** — or **nothing does**.

----------

## Index-Level Design (Performance + Safety)

Critical collections are indexed on:

-   `userId + status`
    
-   `orderId`
    
-   `walletId`
    
-   `paymentReference`
    

This enables:

-   Fast escrow scans
    
-   O(log n) dispute resolution
    
-   Idempotent webhook handling
    
-   Zero table scans under load
    

Indexes are part of the **security model**, not just performance optimization.

----------

## Payment Webhook Security (Paystack)

Webhooks are treated as **hostile input**.

Security measures:

-   SHA-512 HMAC signature verification
    
-   Payload integrity validation
    
-   Unique reference enforcement
    
-   Idempotent processing
    

```ts
if (computedSignature !== receivedSignature) {
  rejectImmediately()
}

```

Replay attacks and duplicate events are neutralized by design.

----------

## Cross-Database Consistency

-   Financial state exists only in MongoDB
    
-   Firebase mirrors only non-sensitive data
    
-   Redis caches frequently accessed reads
    
-   No circular dependencies between databases
    

This prevents cascading failures and data corruption.

----------

## Race Condition Prevention

Campusale prevents:

-   Concurrent wallet mutations
    
-   Double escrow releases
    
-   Duplicate seller payouts
    

Using:

-   MongoDB session locks
    
-   Optimistic concurrency control
    
-   Unique constraints
    

This is **banking-grade logic**, not typical marketplace logic.

----------

## Auditability & Compliance

Every sensitive action logs:

-   User ID
    
-   Role
    
-   IP address
    
-   Timestamp
    
-   Action type
    

This enables:

-   Dispute resolution
    
-   Fraud investigations
    
-   Compliance readiness
    
-   Admin oversight
    

----------

## Why This System Is Hard to Copy

Competitors would need to:

-   Redesign their wallet model
    
-   Eliminate client-side trust
    
-   Introduce atomic transactions
    
-   Rebuild order state machines
    
-   Re-architect their security assumptions
    

Most won’t — because it’s complex, expensive, and requires deep systems thinking.

----------

## What Campusale Really Is

-   ❌ Not a CRUD marketplace
    
-   ❌ Not a Firebase hobby app
    
-   ✅ A transaction correctness engine
    
-   ✅ A fintech-grade escrow system
    
-   ✅ Trust infrastructure for student commerce
    

----------

## Technical One-Liner

> **Campusale enforces trust at the database and transaction layer, not at the UI layer.**

----------

## Vision

Students deserve **enterprise-level financial protection**.

Campusale is building the infrastructure that makes student commerce safe, scalable, and trustworthy.
Architecture is about 85 percent complete 
