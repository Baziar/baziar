<div align="center">

# Morteza Baziar

### Open-source systems builder · Workspace Intelligence · Developer tooling

I build tools that help humans and AI understand the same software system.

[Website](https://baziar.dev) · [Chistiq](https://chistiq.com) · [Workspai](https://www.workspai.com) · [Workspace Intelligence](https://www.workspai.dev) · [LinkedIn](https://linkedin.com/in/baziar) · [X](https://x.com/baziar_dev)

</div>

---

## Current Focus

**Open-source tools that help people and AI understand the same software.**

Software is more than files. It has projects, dependencies, APIs, deployment
settings, documentation, rules, tests, and release checks. I am building
Workspai so developers, CI, IDEs, and AI agents can work from the same current
view of that system. This work is developed in the open at
[Chistiq](https://chistiq.com), the intelligence infrastructure company behind
RapidKit and Workspai.

```mermaid
flowchart TB
    INPUTS["Software system inputs<br/>Projects · Policies · Contracts · Changes · Runtime"]
    INTELLIGENCE["Workspace Intelligence<br/>Model · Graph · Context · Impact · Verify · Explain"]
    OUTPUTS["Saved outputs<br/>Reports · AGENTS.md · Skills · Current status · Release checks"]
    CONSUMERS["Developers · CI · IDEs · AI agents · MCP clients"]

    INPUTS --> INTELLIGENCE --> OUTPUTS --> CONSUMERS
    CONSUMERS -. outcomes and fresh evidence .-> INPUTS

    classDef core fill:#0f172a,color:#f8fafc,stroke:#38bdf8,stroke-width:2px;
    class INTELLIGENCE core;
```

## What I Build

| Project | Role | Start |
| --- | --- | --- |
| **Workspai CLI** | Connect projects, map systems, check changes, and prepare shared context | [Source](https://github.com/chistiq/workspai) · [`npx workspai --help`](https://www.npmjs.com/package/workspai) |
| **Workspai for VS Code** | View workspace status, reports, repairs, and AI workflows in VS Code | [Source](https://github.com/chistiq/rapidkit-vscode) · [Marketplace](https://marketplace.visualstudio.com/items?itemName=rapidkit.rapidkit-vscode) |
| **RapidKit Core** | Create Python projects and add reusable modules, setup, and health checks | [Source](https://github.com/chistiq/rapidkit-core) · [PyPI](https://pypi.org/project/rapidkit-core/) |
| **Workspai.dev** | The public knowledge portal for Workspace Intelligence | [Start learning](https://www.workspai.dev/docs) |

## Try Workspai

Keep an existing project in place and give people and tools the same view of
it:

```bash
cd /absolute/path/to/project
npx workspai adopt .
```

The CLI creates or reuses the minimal default workspace and prints the exact
next shell step. Without the VS Code extension, continue from that workspace
terminal:

```bash
cd ~/.workspai/workspaces/workspai
npx workspai workspace intelligence run --for-agent generic --strict --json
```

Use `generic` for vendor-neutral context, or choose `codex`, `claude`,
`cursor`, or `orca`. The same chain also syncs shared grounding for GitHub
Copilot, VS Code, and `AGENTS.md` consumers.

One command maps the project and its connections, checks what changes may
affect, runs health and release checks, and prepares focused AI context under
`.workspai/`. If the workspace is not ready, the result explains why and points
to the files or reports behind the answer.

Or explore the source: [chistiq/workspai](https://github.com/chistiq/workspai).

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
