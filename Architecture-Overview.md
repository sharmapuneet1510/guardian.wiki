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