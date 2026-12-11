# SmartBus – Architecture Flow Chart

```mermaid
flowchart TD
    subgraph CLIENT["Client Layer"]
        PA["Passenger Application"]
        OA["Operator Application"]
    end

    subgraph ENTRY["Entry Layer"]
        API["REST Controllers<br/>DTO Validation"]
        F["Reservation Facade<br/><i>Facade</i>"]
    end

    subgraph ORCH["Orchestration Layer"]
        M["Journey Management Coordinator<br/><i>Mediator</i>"]
    end

    subgraph MODULES["Functional Modules"]
        R["Smart Route Planner<br/><i>Composite, Iterator</i>"]
        T["Daily Trip Scheduler<br/><i>Builder, Prototype</i>"]
        S["Segment-wise Seat Guardian<br/><i>Proxy, Flyweight, Chain of Responsibility</i>"]
        B["Booking &amp; Ticket Manager<br/><i>State, Command, Template Method,<br/>Decorator, Memento</i>"]
        P["Payment Manager<br/><i>Factory Method, Adapter</i>"]
        RF["Dynamic Refund Engine<br/><i>Strategy, Bridge</i>"]
        N["Passenger Notification<br/><i>Observer</i>"]
        AN["Analytics &amp; Reports<br/><i>Visitor</i>"]
    end

    subgraph DATA["Data Layer"]
        DB[("SmartBus Database<br/>PostgreSQL")]
    end

    subgraph EXT["External Services"]
        PG["Payment Gateways<br/>UPI, Cards, Net Banking"]
        MSG["SMS / Email / App Push"]
    end

    PA --> API
    OA --> API
    API --> F
    F --> M

    M --> R
    M --> T
    M --> S
    M --> B
    M --> P
    M --> RF
    M --> N
    M --> AN

    R --> DB
    T --> DB
    S --> DB
    B --> DB
    P --> DB
    RF --> DB
    N --> DB
    AN --> DB

    P --> PG
    N --> MSG

    S -.->|"lock / confirm / release"| B
    B -.->|"request payment"| P
    B -.->|"cancel request"| RF
    RF -.->|"refund payout"| P
    B -.->|"booking events"| N
    T -.->|"schedule changes"| N

    classDef client fill:#E3F2FD,stroke:#1565C0,color:#0D47A1
    classDef entry fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    classDef orch fill:#FFF3E0,stroke:#EF6C00,color:#E65100
    classDef module fill:#F3E5F5,stroke:#6A1B9A,color:#4A148C
    classDef data fill:#ECEFF1,stroke:#455A64,color:#263238
    classDef ext fill:#FFEBEE,stroke:#C62828,color:#B71C1C

    class PA,OA client
    class API,F entry
    class M orch
    class R,T,S,B,P,RF,N,AN module
    class DB data
    class PG,MSG ext
```

**Legend:** solid arrows are the call flow (Mediator to modules, modules to database and external services). Dotted arrows are logical collaboration between modules, which is always routed through the Mediator at runtime.
