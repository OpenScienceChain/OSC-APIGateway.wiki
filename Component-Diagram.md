
# OSC-IS Component Architecture
## Overview
<img width="1731" height="700" alt="OSC-IS_Components_BC_Integration drawio" src="https://github.com/user-attachments/assets/39245b61-1725-44f9-9bb7-7045b780566d" />






The Open Science Chain Information System (OSC-IS) is a hybrid application that combines traditional web application patterns with blockchain technology to provide immutable artifact tracking and verification. This document describes the component architecture and the interactions between system components.

![Component Diagram](./diagrams/component-diagram.png)

---

## Core Components

### API Gateway

The **API Gateway** serves as the central coordinator of the entire system, acting as the single entry point for all client interactions. It is responsible for:

- **Authentication & Authorization**: All requests require a valid JWT token. The gateway validates tokens and enforces role-based access control before processing any request.
- **Artifact Management**: Handles the creation, updating, and retrieval of artifacts from the PostgreSQL database.
- **Event Publishing**: Publishes domain events (`artifact.submit`, `artifact.update`) to the message queue for asynchronous processing.
- **Command Issuance**: Issues verification commands (`artifact.verify`) to trigger blockchain operations.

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
- View artifact status and blockchain verification history
- Track the submission pipeline status in real-time

---

## Asynchronous Processing Architecture

### Why Asynchronous?

The OSC-IS employs an **event-driven, asynchronous architecture** for blockchain operations. This design decision was made to optimize **User Experience (UX)** for the following reasons:

1. **Blockchain Latency**: Hyperledger Fabric transactions require consensus across multiple peers, which can take several seconds. Blocking the user interface during this process would create an unacceptable experience.

2. **Resilience**: Asynchronous processing allows the system to queue operations during network issues or peer unavailability, ensuring no user submissions are lost.

3. **Scalability**: Decoupling the API from blockchain operations allows independent scaling of web-facing components and blockchain workers based on demand.

4. **Feedback Loop**: Users receive immediate acknowledgment of their submission while the system processes the blockchain transaction in the background.

### The Artifact Submission Flow

When a user submits a new artifact, the following sequence occurs:
