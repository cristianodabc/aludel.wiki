Welcome to the **Aludel** wiki!

Aludel is a Phoenix-native workbench for evaluating prompts with real visibility. It helps teams compare provider behavior, track prompt history, and turn important scenarios into repeatable regression suites.

```mermaid
flowchart LR
    A[Design Prompt] --> B[Run Across Providers]
    B --> C[Review Responses]
    C --> D[Validate With Test Suites]
    D --> E[Track Cost, Latency, and Version History]
```

## What Is Forged Here

- Multi-provider prompt execution from one workspace
- Native provider calls or app-callback execution against your real workflow
- Versioned prompt templates with `{{variable}}` interpolation
- Repeatable evaluation suites with string, field, and deep JSON assertions
- Optional document attachments for suite test cases
- Separate typed project groupings for prompts and suites
- PostgreSQL-backed metrics for latency, tokens, execution state, and estimated cost
- Copy actions and raw JSON exports for run and suite inspection
- Configurable document storage backends for local development and cloud deployments

## The Workbench

### Get Started

- [Installation](./Installation) - How to light the furnace: embedded, standalone, Docker, and storage setup
- [Quick Start](./Quick-Start) - The first working loop, from provider setup to results
- [Providers](./Providers) - The available reagents: OpenAI, Anthropic, Google Gemini, and Ollama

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
