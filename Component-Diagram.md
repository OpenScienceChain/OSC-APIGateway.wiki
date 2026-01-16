
# OSC-IS Component Architecture
## Overview







The Open Science Chain Information System (OSC-IS) is a hybrid application that combines traditional web application patterns with blockchain technology to provide immutable artifact tracking and verification. This document describes the component architecture and the interactions between system components.

<img width="1731" height="500" alt="OSC-IS_Components_BC_Integration drawio" src="https://github.com/user-attachments/assets/39245b61-1725-44f9-9bb7-7045b780566d" />

---

## Core Components

### API Gateway

The **API Gateway** serves as the central coordinator of the entire system, acting as the single entry point for all client interactions. It is responsible for:

- **Authentication & Authorization**: All requests require a valid JWT token. The gateway validates tokens and enforces role-based access control before processing any request.
- **Artifact Management**: Handles the creation, updating, and retrieval of artifacts from the PostgreSQL database.
- **Event Publishing**: Publishes domain events (`artifact.submit`, `artifact.update`) to the message queue for asynchronous processing.


The API Gateway interacts directly with:
- **Web Application**: Serves as the backend for all user-initiated operations
- **PostgreSQL Database**: Performs CRUD operations for artifact metadata and user data
- **RabbitMQ**: Publishes events for asynchronous processing by worker components
- **Get History Worker**: Delegates blockchain history queries for artifact provenance

---

### Web Application

The **Web Application** is the user-facing component that provides the interface for interacting with the system. Users can:

- Submit new artifacts for blockchain registration
- Update existing artifact metadata
- View artifact status and blockchain history
- Track the submission status in real-time

---

## Asynchronous Processing Architecture

### Why Asynchronous?

The OSC-IS employs an **event-driven, asynchronous architecture** for blockchain operations. This design decision was made to optimize **User Experience (UX)** for the following reasons:

1. **Blockchain Latency**: Hyperledger Fabric transactions require consensus across multiple peers, which can take several seconds. Blocking the user interface during this process would create an unacceptable experience.

2. **Resilience**: Asynchronous processing allows the system to queue operations during network issues or peer unavailability, ensuring no user submissions are lost.

3. **Scalability**: Decoupling the API from blockchain operations allows independent scaling of web-facing components and blockchain workers based on demand.

4. **Feedback Loop**: Users receive immediate acknowledgment of their submission while the system processes the blockchain transaction in the background.

---

## Message Queue Components

### Submission Queue (RabbitMQ)

The message broker uses a **topic exchange** pattern with the following queues:

| Queue | Publisher | Consumer | Purpose |
|-------|-----------|----------|---------|
| `artifact.submit.queue` | API Gateway | Submission Worker | New artifact submissions |
| `artifact.update.queue` | API Gateway | Submission Worker | Artifact metadata updates |
| `artifact.submitted.queue` | Submission Worker | Submission Listener | Blockchain confirmation events |
| `artifact.updated.queue` | Submission Worker | Submission Listener | Update confirmation events |

### Submission Worker

The **Submission Worker** is responsible for:

- Consuming artifact submission and update events from the queue
- Invoking the Fabric Bridge to execute blockchain transactions
- Publishing confirmation events upon successful blockchain commits
- Handling retries and dead-letter scenarios for failed transactions

### Submission Listener

The **Submission Listener** completes the feedback loop by:

- Consuming confirmation events from the Submission Worker
- Updating artifact status in PostgreSQL thru the API Gateway (PENDING → SUCCESS)
- Enabling real-time status updates in the Web Application

---

## Blockchain Integration Components

### Get History Worker (GHW)

The **Get History Worker** provides **synchronous** access to blockchain artifact history. When a user requests the complete provenance chain of an artifact, the GHW:

1. Receives the request from the API Gateway
2. Queries the Fabric Bridge for the artifact's transaction history
3. Returns the complete history to the API Gateway for display

#### Why Synchronous?

Currently, the GHW operates synchronously because:

- History queries are read-only operations that don't require consensus
- Users expect immediate results when viewing artifact history
- The response payload is needed directly in the UI

> **Future Enhancement**: In future revisions, the GHW can be refactored to support asynchronous calls if query latency becomes a concern at scale, potentially implementing caching strategies or background pre-fetching of frequently accessed histories.

### Fabric Bridge

The **Fabric Bridge** implements the **Facade Pattern** to abstract the complexity of Hyperledger Fabric interactions. It synthesizes all blockchain operations into simple, standardized gRPC calls:

| Operation | Chaincode Function | Description |
|-----------|-------------------|-------------|
| Submit Artifact | `CreateArtifact` | Records new artifact on the ledger |
| Update Artifact | `UpdateArtifactDetails` | Appends update transaction to artifact history |
| Get History | `GetArtifactHistory` | Retrieves complete transaction history for an artifact |

#### Benefits of the Facade Approach

1. **Simplified Integration**: Internal services don't need to understand Fabric SDK complexities, wallet management, or peer communication protocols.

2. **Centralized Identity Management**: The Fabric Bridge manages the service identity (wallet, certificates, private keys) in a single, secured location.

3. **Protocol Abstraction**: Upstream services communicate via standard gRPC/HTTP, while the bridge handles Fabric-specific protocols (gRPC over TLS to peers).

4. **Maintainability**: Changes to Fabric SDK versions or chaincode interfaces only require updates to the Fabric Bridge, not all consuming services.

5. **Security Isolation**: Cryptographic materials (private keys, certificates) are isolated to the Fabric Bridge, reducing the attack surface.

---

## Blockchain Network Components

### Hyperledger Fabric Peers

The system connects to a Hyperledger Fabric network consisting of:

- **Peer Nodes**: Execute and validate transactions, maintain the ledger
- **Certificate Authorities (CAs)**: Issue and manage identities for network participants
- **Orderer**: Establishes transaction ordering and block creation
- **CouchDB**: Provides rich query capabilities for the world state

### Chaincode as a Service (CCaaS)

The OSC-IS chaincode is deployed using the **Chaincode as a Service (CCaaS)** model, which provides significant operational advantages:

1. **Independent Deployment**: Chaincode runs as an external service, separate from peer nodes, enabling independent scaling and updates.

2. **Simplified DevOps**: New chaincode versions can be deployed without restarting peer nodes, facilitating:
   - Continuous Integration/Continuous Deployment (CI/CD) pipelines
   - Blue-green deployments for zero-downtime updates
   - Rapid iteration during development

3. **Language Flexibility**: CCaaS allows chaincode to be written in any language that supports gRPC, not just those with native Fabric SDK support.

4. **Debugging & Monitoring**: External chaincode services can be instrumented with standard observability tools (logging, metrics, tracing) more easily than embedded chaincode.

---

## Data Persistence

### PostgreSQL (Main Relational Database)

The PostgreSQL database serves as the **system of record** for:

- User accounts and authentication data
- Artifact metadata and current status
- Application configuration and audit logs

The database works in conjunction with the blockchain:
- **PostgreSQL**: Fast queries, complex joins, current state
- **Blockchain**: Immutable history, cryptographic verification, audit trail

### Secret/Credential Store

Sensitive credentials are managed through a dedicated secret store:

- Fabric identity files (certificates, private keys)
- Database credentials
- API keys and JWT secrets

The Fabric Bridge accesses the wallet (certificate + private key) via a **read-only mount**, ensuring credentials cannot be modified by the application layer.

---

## Summary

The OSC-IS component architecture balances the need for responsive user experiences with the inherent latency of blockchain consensus mechanisms. By employing:

- **Asynchronous event-driven processing** for blockchain writes
- **Synchronous queries** for blockchain reads (with future async capability)
- **Facade pattern** for blockchain abstraction
- **CCaaS deployment** for operational flexibility

The system achieves a robust, maintainable, and user-friendly architecture that leverages the benefits of both traditional web application patterns and distributed ledger technology.
