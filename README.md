# AurenOps — Agentic AI Operations Platform

<p align="center">
  <strong>From AI decisions to controlled execution.</strong>
</p>

<p align="center">
  An agentic operations platform that transforms natural-language requests into structured, multi-step workflows with validation, human-in-the-loop approvals, execution tracking, and auditability.
</p>

<p align="center">
  <a href="https://auren-ops.vercel.app/">Live Demo</a> ·
  <a href="https://github.com/shatakshi-1404/AurenOps">Source Code</a> ·
  <a href="https://aurenops.onrender.com">Backend</a>
</p>

---

## Overview

Modern organizations rely on multiple tools, repetitive operational processes, and manual coordination to execute everyday tasks. Although AI models can understand instructions and generate plans, allowing them to execute operations without proper controls introduces reliability, security, and accountability challenges.

**AurenOps** explores a controlled approach to agentic automation.

It is an AI-powered operations platform that converts user requests into structured workflows, coordinates multi-step execution, validates operations, and introduces human approval wherever intervention is required.

Instead of allowing an AI model to execute arbitrary actions, AurenOps separates decision-making from execution. Operations pass through defined validation and authorization boundaries, while execution states and activity records provide visibility into what happened.

The goal is to make AI-driven automation more reliable, observable, and controllable.

## Key Features

### Agentic Workflow Orchestration

- Converts operational requests into structured workflows.
- Supports multi-step task execution.
- Coordinates dependent operations.
- Tracks workflow and execution states.
- Handles validation and execution failures.
- Separates planning from controlled execution.

### Human-in-the-Loop Approvals

- Approval checkpoints for sensitive operations.
- Human review before authorized execution.
- Explicit approval and rejection workflows.
- Controlled execution after approval.
- Improved accountability for AI-assisted operations.

### Role-Based Access Control

AurenOps supports role-based access with distinct responsibilities:

| Role | Responsibility |
|---|---|
| Admin | Administrative access and platform management |
| Owner | Ownership and operational oversight |
| Operator | Workflow operations and execution |
| Viewer | Read-only access and monitoring |

### Execution Tracking

- Tracks workflow execution progress.
- Maintains operation statuses.
- Records execution outcomes.
- Supports operational visibility.
- Helps identify failed or incomplete operations.

### Validation and Safety

- Validates operations before execution.
- Enforces authorization boundaries.
- Supports approval-based execution.
- Prevents uncontrolled AI-driven actions.
- Maintains execution history for accountability.

### Auditability and Observability

- Persistent operational records.
- Execution and approval tracking.
- Workflow status visibility.
- Structured backend responses.
- Health monitoring.

---

## System Architecture

AurenOps follows a modular architecture in which AI-assisted workflow coordination is separated from backend-controlled execution.

```mermaid
flowchart TD
    U[User] --> UI[React Frontend]
    UI --> API[FastAPI Backend]

    API --> AUTH[Authentication and RBAC]
    AUTH --> ORCH[Agentic Workflow Orchestrator]

    ORCH --> PLAN[Task Planning]
    PLAN --> VALIDATE[Operation Validation]

    VALIDATE --> APPROVAL{Approval Required?}

    APPROVAL -->|Yes| HUMAN[Human Review]
    HUMAN -->|Approved| EXEC[Execution Engine]
    HUMAN -->|Rejected| REJECT[Rejected / Cancelled]

    APPROVAL -->|No| EXEC

    EXEC --> TRACK[Execution Tracking]
    TRACK --> DB[(Neon PostgreSQL)]

    DB --> AUDIT[Audit and Activity Records]
    TRACK --> RESULT[Workflow Result]

    RESULT --> UI
```

### Architectural Principles

**1. Planning and execution are separate**

AI-assisted planning does not automatically grant permission to perform an operation. The backend controls execution through defined validation and authorization logic.

**2. Human oversight is part of the workflow**

Sensitive operations can require explicit approval before execution. This creates a controlled boundary between AI recommendations and real-world actions.

**3. Access is role-aware**

Different users have different permissions. Authorization is enforced by the backend rather than relying only on frontend visibility.

**4. Execution is observable**

Workflow progress, approval decisions, and execution outcomes are tracked to make automated operations easier to inspect and debug.

**5. Persistent operational state**

Workflow and execution records are stored in PostgreSQL, allowing the application to maintain operational history.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, TypeScript |
| Backend | Python, FastAPI |
| Database | Neon PostgreSQL |
| AI | LLM-powered agentic workflows |
| Authentication | Role-based access control |
| Workflow Management | Multi-step orchestration |
| Deployment | Vercel, Render |

---

## How AurenOps Works

A typical workflow follows these stages:

### 1. User Request

A user submits an operational request through the application.

### 2. Request Understanding

The backend processes the request and coordinates the AI-assisted workflow.

### 3. Workflow Planning

The system determines the required steps and organizes them into a structured execution flow.

### 4. Validation

Planned operations are checked against application rules and authorization constraints.

### 5. Human Approval

If an operation requires human oversight, it enters a pending approval state.

An authorized user can review the operation and approve or reject it.

### 6. Controlled Execution

Approved operations proceed through the backend execution layer.

### 7. Tracking and Persistence

Execution status and outcomes are recorded in the database.

### 8. Result Delivery

The user receives the workflow outcome through the application interface.

---

## Human-in-the-Loop Execution

One of the central design decisions in AurenOps is that an AI-generated plan should not automatically become an executed operation.

The platform introduces an approval boundary:

```mermaid
flowchart TD
    A[AI-generated Plan] --> B[Backend Validation]
    B --> C{Approval Required?}

    C -->|Yes| D[Pending Approval]
    D --> E{Human Decision}

    E -->|Approve| F[Execute Operation]
    E -->|Reject| G[Stop Operation]

    C -->|No| H[Authorized Execution]

    F --> I[Record Outcome]
    G --> J[Record Rejection]
    H --> I

    I --> K[Update Workflow Status]
    J --> K
```

This approach helps address an important challenge in agentic AI systems: maintaining human control while still benefiting from automation.

---

## Role-Based Access Control

AurenOps uses multiple roles to separate operational responsibilities.

The application distinguishes between users who administer the platform, own operations, execute workflows, and monitor activity.

This helps establish clearer authorization boundaries and reduces the risk of unrestricted access to sensitive operations.

---

## Project Structure

```text
AurenOps/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   └── ...
│   │
│   └── ...
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
└── README.md
```

*The directory tree above is a high-level representation. Adjust it to match the current repository structure.*

---

## Getting Started

### Prerequisites

- Python 3.11+
- Node.js
- Neon PostgreSQL database
- Required AI provider credentials

### 1. Clone the Repository

```bash
git clone https://github.com/shatakshi-1404/AurenOps.git
cd AurenOps
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Linux/macOS:

```bash
source .venv/bin/activate
```

Install dependencies using the repository's dependency file:

```bash
pip install -r requirements.txt
```

### 3. Environment Configuration

Create the backend environment file using the project's configuration.

Typical configuration categories include:

```env
DATABASE_URL=
JWT_SECRET=
```

Add the AI provider and other application settings required by the actual backend configuration.

Never commit API keys, database credentials, or other secrets.

### 4. Start the Backend

Use the FastAPI entry point configured in the repository.

For example, if the application entry point is `app.main:app`:

```bash
uvicorn app.main:app --reload --port 8000
```

### 5. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend development URL will be displayed in the terminal.

---

## Engineering Highlights

AurenOps demonstrates practical engineering concepts in agentic AI and backend development:

- Agentic workflow coordination.
- Multi-step execution management.
- Human-in-the-loop approval architecture.
- Separation of AI planning and backend execution.
- Role-based access control.
- Backend validation and authorization.
- Persistent workflow state.
- Execution tracking and auditability.
- Full-stack application development.
- Cloud deployment.

---

## Why AurenOps?

AurenOps explores a practical question in applied AI:

**How can we build AI agents that do more than generate answers, while still keeping their actions controlled, validated, and observable?**

The project focuses on bridging the gap between AI reasoning and reliable operational execution.

It demonstrates how agentic systems can be designed around explicit workflows, backend-enforced rules, human oversight, and persistent execution records.

---

## Future Scope

Potential improvements include:

- Advanced workflow planning and recovery.
- More external tool and service integrations.
- Improved execution observability.
- Workflow retries and failure recovery.
- Advanced audit analytics.
- More granular permission policies.
- Expanded multi-agent coordination.

---

## Author

**Shatakshi Prasad**

Computer Science Undergraduate | AI/ML & Backend Engineering

- GitHub: [@shatakshi-1404](https://github.com/shatakshi-1404)
- LinkedIn: [Shatakshi Prasad](https://www.linkedin.com/in/shatakshi-prasad/)
- Portfolio: [portfolio-ry1a.vercel.app](https://portfolio-ry1a.vercel.app/)

---

<p align="center">
  <strong>AurenOps — From AI decisions to controlled execution.</strong>
</p>

<p align="center">
  If you find this project interesting, consider giving it a ⭐ on GitHub.
</p>
