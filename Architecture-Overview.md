# Architecture Overview

GUARDIAN follows a layered, event-driven architecture.

```mermaid
flowchart LR
    subgraph Ingestion
        CW[Camera Worker]
    end

    subgraph Vision
        VP[Vision Pipeline]
    end

    subgraph Application
        EB[Event Dispatcher]
        IM[Incident Manager]
        EE[Escalation Engine]
        IR[Identity Resolver]
        AL[Audit Logger]
    end

    subgraph UI
        UIX[Dashboard / Admin / Incidents]
    end

    subgraph Storage
        ST[(Local Storage)]
    end

    CW --> VP --> EB
    EB --> IM --> EE
    EB --> IR

    IM --> ST
    EB --> ST
    EE --> ST
    IR --> ST
    AL --> ST

    UIX <--> IM
    UIX <--> EE
    UIX <--> IR
    UIX --> AL
 ```

Architectural Guarantees
- One camera failure never crashes the system
	•	All state transitions are auditable
	•	UI never owns business logic

---

## ===============================
## 🎥 CAMERA WORKERS
## ===============================

```md
# Camera Workers

Each camera runs inside its own isolated worker process.

```mermaid
flowchart TB
    CM[Camera Manager] --> W1[Camera Worker 1]
    CM --> W2[Camera Worker 2]
    CM --> WN[Camera Worker N]

    W1 --> EB[Event Dispatcher]
    W2 --> EB
    WN --> EB
 ```