# Mermaid Diagram Patterns for READMEs

Common architecture diagram patterns for use in the Fancy tier. Pick the pattern that best matches the project's architecture.

## Table of Contents
1. [Web Application (Client-Server)](#web-application)
2. [Microservices](#microservices)
3. [CLI Tool Pipeline](#cli-tool-pipeline)
4. [Data Pipeline / ETL](#data-pipeline)
5. [Library / SDK](#library--sdk)
6. [Event-Driven Architecture](#event-driven)
7. [Mobile App Architecture](#mobile-app)

---

## Web Application

```mermaid
graph TB
    Client[🌐 Browser / Client]
    API[⚡ API Server]
    Auth[🔐 Auth]
    DB[(🗄️ Database)]
    Cache[📦 Cache]
    Storage[☁️ Object Storage]

    Client -->|HTTP/WS| API
    API --> Auth
    API --> DB
    API --> Cache
    API --> Storage
```

## Microservices

```mermaid
graph TB
    Gateway[🌐 API Gateway]

    subgraph Services
        SvcA[📦 Service A]
        SvcB[📦 Service B]
        SvcC[📦 Service C]
    end

    MQ[📨 Message Queue]
    DB_A[(DB A)]
    DB_B[(DB B)]

    Gateway --> SvcA
    Gateway --> SvcB
    SvcA --> MQ
    MQ --> SvcC
    SvcA --> DB_A
    SvcB --> DB_B
```

## CLI Tool Pipeline

```mermaid
graph LR
    Input[📄 Input] --> Parse[🔍 Parse]
    Parse --> Transform[⚙️ Transform]
    Transform --> Validate[✅ Validate]
    Validate --> Output[📤 Output]
```

## Data Pipeline

```mermaid
graph LR
    Source[📊 Data Source] --> Extract[Extract]
    Extract --> Transform[Transform]
    Transform --> Load[Load]
    Load --> DW[(Data Warehouse)]
    DW --> Dashboard[📈 Dashboard]
```

## Library / SDK

```mermaid
graph TB
    App[Your Application]

    subgraph SDK
        Core[Core Module]
        Auth[Auth]
        API[API Client]
        Utils[Utilities]
    end

    App --> Core
    Core --> Auth
    Core --> API
    Core --> Utils
```

## Event-Driven

```mermaid
graph TB
    Producer[📤 Producer]
    Bus[📨 Event Bus]

    subgraph Consumers
        C1[Handler A]
        C2[Handler B]
        C3[Handler C]
    end

    Store[(Event Store)]

    Producer --> Bus
    Bus --> C1
    Bus --> C2
    Bus --> C3
    Bus --> Store
```

## Mobile App

```mermaid
graph TB
    UI[📱 UI Layer]
    VM[🧠 ViewModel]
    Repo[📦 Repository]
    Local[(💾 Local DB)]
    Remote[☁️ Remote API]

    UI --> VM
    VM --> Repo
    Repo --> Local
    Repo --> Remote
```

---

## Tips for README Diagrams

- Keep it to 5-10 nodes maximum — READMEs need simplicity
- Use emojis in node labels for visual appeal (🔐 🗄️ ⚡ 📦 🌐)
- Use subgraphs sparingly, only when grouping genuinely helps understanding
- Label edges only when the relationship isn't obvious
- Prefer `graph TB` (top-to-bottom) for hierarchical architectures
- Prefer `graph LR` (left-to-right) for pipeline/flow architectures
- Use shape variations: `[]` for services, `[()]` for databases, `{}` for decisions
