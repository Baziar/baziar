<div align="center">

# Morteza Baziar

### Open-source systems builder · Workspace Intelligence · Developer tooling

I build tools that help humans and AI understand the same software system.

[Website](https://baziar.dev) · [Workspai](https://www.workspai.com) · [Workspace Intelligence](https://workspai.dev) · [LinkedIn](https://linkedin.com/in/baziar) · [X](https://x.com/baziar_dev)

</div>

---

## Current Focus

**Open-Source Workspace Intelligence for Software Systems.**

Software is more than files. It has projects, runtimes, dependencies, policies,
evidence, release gates, and people making decisions around it. I am building
Workspai so developers, CI, IDEs, and AI agents can work from one shared,
evidence-backed model of that system.

```mermaid
flowchart TB
    INPUTS["Software system inputs<br/>Projects · Policies · Contracts · Changes · Runtime"]
    INTELLIGENCE["Workspace Intelligence<br/>Model · Graph · Context · Impact · Verify · Explain"]
    OUTPUTS["Evidence-backed outputs<br/>Reports · AGENTS.md · Skills · Freshness · Release gates"]
    CONSUMERS["Developers · CI · IDEs · AI agents · MCP clients"]

    INPUTS --> INTELLIGENCE --> OUTPUTS --> CONSUMERS
    CONSUMERS -. outcomes and fresh evidence .-> INPUTS

    classDef core fill:#0f172a,color:#f8fafc,stroke:#38bdf8,stroke-width:2px;
    class INTELLIGENCE core;
```

## What I Build

| Project | Role | Start |
| --- | --- | --- |
| **Workspai CLI** | Model, context, impact, verification, agent grounding, and workspace governance | [`npx workspai --help`](https://www.npmjs.com/package/workspai) |
| **Workspai for VS Code** | Visual workspace operations, evidence, repair, and AI workflows | [Marketplace](https://marketplace.visualstudio.com/items?itemName=rapidkit.rapidkit-vscode) |
| **RapidKit Core** | Python engine for project generation, modules, and doctor workflows | [PyPI](https://pypi.org/project/rapidkit-core/) |
| **Workspai.dev** | The public knowledge portal for Workspace Intelligence | [Start learning](https://workspai.dev/docs) |

## Try Workspai

Bring an existing project into the architecture:

```bash
npx workspai adopt ../existing-project --json
cd ~/.workspai/workspaces/workspai
npx workspai workspace model --json --write
npx workspai workspace context --for-agent --json --write
npx workspai workspace verify --strict --json
```

Or explore the source: [rapidkitlabs/workspai](https://github.com/rapidkitlabs/workspai).

## Engineering Principles

- Evidence before confidence.
- Architecture before feature count.
- Existing software should not need a rewrite to become understandable.
- Agent instructions should be generated, scoped, inspectable, and fresh.
- Open source earns trust through working contracts, tests, and honest boundaries.

## Selected Stack

TypeScript · Python · React · Next.js · FastAPI · NestJS · Go · PostgreSQL · Docker · GitHub Actions

---

<div align="center">

Open to thoughtful collaboration on developer tools, software architecture, and
AI-ready engineering systems.

[`baziar@live.com`](mailto:baziar@live.com)

</div>
