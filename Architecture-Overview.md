# Architecture Overview

GUARDIAN follows a layered, event-driven architecture.

```mermaid
flowchart LR
    subgraph Ingestion
        CW[Camera Worker(s)]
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