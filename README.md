<div align="center">

# Morteza Baziar

### Open-source developer tools · Software architecture · Workspace Intelligence

I build software that helps developers and AI coding agents understand the
systems behind a codebase.

[Website](https://baziar.dev) · [Chistiq](https://chistiq.com) · [Workspai](https://www.workspai.com) · [Workspace Intelligence](https://www.workspai.dev) · [LinkedIn](https://linkedin.com/in/baziar) · [X](https://x.com/baziar_dev)

</div>

---

## What I’m Building

I work on developer tooling, software architecture, and practical ways to give
people and AI coding agents a shared view of a software system.

A real project includes more than source files: it has dependencies, APIs,
deployment configuration, documentation, project-specific tools, tests, and
release requirements. Through [Chistiq](https://chistiq.com), I build
[Workspai](https://github.com/chistiq/workspai), an open-source Workspace
Intelligence CLI and VS Code extension that connects observed project context,
change information, graph evidence, and engineering checks.

The architecture is designed for workspaces with multiple projects and
different languages or runtimes. Workspai keeps project scope distinct from
workspace scope, reports evidence limits, and prepares context that an agent
host can consume. Host instructions and optional hooks improve a workflow;
they do not prove that every host or model has loaded or obeyed them.

## Projects

| Project | Focus | Links |
| --- | --- | --- |
| **Workspai CLI** | Workspace and project context, software maps, graph evidence, change impact, diagnostics, and agent handoffs | [Source](https://github.com/chistiq/workspai) · [npm](https://www.npmjs.com/package/workspai) |
| **Workspai for VS Code** | Workspace Intelligence and supported workflows in the editor | [Source](https://github.com/chistiq/rapidkit-vscode) · [Marketplace](https://marketplace.visualstudio.com/items?itemName=rapidkit.rapidkit-vscode) |
| **RapidKit Core** | Python project generators, reusable modules, and setup workflows | [Source](https://github.com/chistiq/rapidkit-core) · [PyPI](https://pypi.org/project/rapidkit-core/) |
| **Workspai.dev** | Documentation and learning resources for Workspace Intelligence | [Explore the guides](https://www.workspai.dev/docs) |

## Try Workspai

Connect an existing project from its own directory:

    npx workspai adopt .

Prepare task context for an agent, using a request file or the host's structured
input channel:

    printf '%s\n' 'Describe the task here.' > request.txt
    npx workspai agent context --project . --for-agent generic --task-stdin --view route < request.txt

Refresh the linked workspace view when project or configuration changes affect
it:

    npx workspai workspace intelligence run --for-agent generic --strict --json

The source repository stays in place. Workspai records its project lens and
resolves the governing workspace through the project binding. For a multi-project
workspace, first confirm the intended project; use a workspace-wide route only
when the request concerns multiple members.

## Engineering Principles

- Evidence before confidence.
- Canonical models before derived projections.
- Explicit scope before broad discovery.
- Helpful agent guidance with honest host-enforcement limits.
- Open-source tools that are inspectable, maintainable, and useful across
  different project stacks.

---

<div align="center">

Open to thoughtful collaboration on open-source developer tools, software
architecture, and AI-ready engineering workflows.

baziar@live.com

</div>
