# Architecture Overview

GUARDIAN follows a **layered, event-driven architecture**.

```mermaid
flowchart LR
    Camera --> Vision
    Vision --> Events
    Events --> Incidents
    Incidents --> Escalation
    Escalation --> UI
    UI --> Audit
    Incidents --> Storage
```
# Identity & People Search

GUARDIAN remembers people across time.

---

## Identity Resolution
- Unknown people get temporary IDs
- Once registered, history is relabeled
- Original data is never destroyed

---

## Search Capabilities
- Last seen location
- Camera history
- Incident involvement

---

# 🎥 Camera Workers

```md
# Camera Workers

Each camera runs inside its own **worker process**.

```mermaid
flowchart TB
    Manager --> Worker1
    Manager --> Worker2
    Manager --> WorkerN
```