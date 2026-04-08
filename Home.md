Welcome to the **Aludel** wiki!

<img width="300" alt="image" src="https://github.com/user-attachments/assets/2b0e6c2e-f3d7-433b-9160-63f2b05b16c0" />

Aludel is a Phoenix-based workbench for refining prompts, comparing model behavior, and tracing how each revision alters the final alloy of quality, latency, and cost.

```mermaid
flowchart LR
    A[Design Prompt] --> B[Run Across Providers]
    B --> C[Review Responses]
    C --> D[Validate With Test Suites]
    D --> E[Track Cost, Latency, and Version History]
```

## What Is Forged Here

- Multi-provider prompt execution from one workspace
- Versioned prompt templates with `{{variable}}` interpolation
- Repeatable evaluation suites with assertion-based validation
- Separate typed project groupings for prompts and suites
- PostgreSQL-backed metrics for latency, tokens, and estimated cost

## The Workbench

### Get Started

- [Installation](./Installation) - How to light the furnace: standalone, embedded, and Docker deployment paths
- [Quick Start](./Quick-Start) - The first working ritual, from provider setup to results
- [Providers](./Providers) - The available reagents: OpenAI, Anthropic, and Ollama

### Understand the System

- [Architecture](./Architecture) - The chambers, conduits, and execution flow beneath the surface
- [Data Model](./Data-Model) - Core entities, relationships, and storage choices
- [Prompts](./Prompts) - Template syntax, versioning, and the prompt lifecycle
- [Roadmap](./Roadmap) - Milestones, priorities, and the next stages of the workbench

## Suggested Path

1. [Installation](./Installation)
2. [Quick Start](./Quick-Start)
3. [Providers](./Providers)
4. [Architecture](./Architecture)
5. [Data Model](./Data-Model)

## Community

- [Issues](https://github.com/ccarvalho-eng/aludel/issues)
- [Discussions](https://github.com/ccarvalho-eng/aludel/discussions)
