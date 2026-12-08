# Hi, I'm Grace 👋

I'm interested in how we make AI agents useful, reliable, and safe to run in the real world.

I spend a lot of time building with OpenClaw, experimenting with durable workflows and shared memory, and working on the infrastructure around multi-agent systems. I also enjoy developer tooling, CI/CD, and removing friction from the way software gets built and shipped.

## Things I'm exploring

- Shared memory and durable context across agents
- Agent delegation, coordination, and lifecycle management
- OpenClaw plugins and LangGraph workflows
- Permissions, observability, and human oversight for AI systems
- Better developer and contributor experiences

## Shared agent memory

I'm particularly interested in how agents can share durable context without making every conversation permanent or universally visible.

I'm working on semantic recall, temporal knowledge, provenance, scoped access, and reliable archival, along with an OpenClaw integration for connecting agents to MemPalace.

## Projects

| Project | What it does |
|---|---|
| [OpenClaw MemPalace Memory](https://github.com/ggettert/openclaw-mempalace-memory) | Gives OpenClaw agents lasting MemPalace memory, recalling before each turn and remembering only the chats you allow |
| [OpenClaw LangGraph Bridge](https://github.com/ggettert/openclaw-langgraph-bridge) | Connects OpenClaw conversations to durable LangGraph workflows |
| [FleetMind](https://github.com/Continuous-Agentics/fleetmind) | Deploys and manages OpenClaw multi-agent fleets |
| [FleetMind Delegation](https://github.com/Continuous-Agentics/fleetmind-delegation) | Provides shared task-delegation components for FleetMind and OpenClaw |

## Packages

[![npm: MemPalace memory](https://img.shields.io/npm/v/@ggettert/openclaw-mempalace-memory?label=mempalace-memory)](https://www.npmjs.com/package/@ggettert/openclaw-mempalace-memory)
[![npm: LangGraph bridge](https://img.shields.io/npm/v/@ggettert/openclaw-langgraph-bridge?label=langgraph-bridge)](https://www.npmjs.com/package/@ggettert/openclaw-langgraph-bridge)
[![npm: FleetMind](https://img.shields.io/npm/v/@continuous-agentics/fleetmind?label=fleetmind)](https://www.npmjs.com/package/@continuous-agentics/fleetmind)
[![npm: delegation-core](https://img.shields.io/npm/v/@continuous-agentics/delegation-core?label=delegation-core)](https://www.npmjs.com/package/@continuous-agentics/delegation-core)
[![npm: OpenClaw delegation](https://img.shields.io/npm/v/@continuous-agentics/openclaw-fleetmind-delegation?label=openclaw-delegation)](https://www.npmjs.com/package/@continuous-agentics/openclaw-fleetmind-delegation)

- [`@ggettert/openclaw-mempalace-memory`](https://www.npmjs.com/package/@ggettert/openclaw-mempalace-memory) — MemPalace memory for OpenClaw agents, with privacy rules for which chats are remembered
- [`@ggettert/openclaw-langgraph-bridge`](https://www.npmjs.com/package/@ggettert/openclaw-langgraph-bridge) — durable LangGraph workflows from OpenClaw conversations
- [`@continuous-agentics/fleetmind`](https://www.npmjs.com/package/@continuous-agentics/fleetmind) — tools for deploying and managing OpenClaw agent fleets
- [`@continuous-agentics/delegation-core`](https://www.npmjs.com/package/@continuous-agentics/delegation-core) — shared, versioned task-delegation contracts
- [`@continuous-agentics/openclaw-fleetmind-delegation`](https://www.npmjs.com/package/@continuous-agentics/openclaw-fleetmind-delegation) — OpenClaw integration for FleetMind delegation

## Open source

I enjoy contributing to projects in the agent-tooling ecosystem, including [MemPalace](https://github.com/mempalace/mempalace) and [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw). Most recently, I added [SSH over AWS Session Manager](https://github.com/openclaw/crabbox/pull/3128) to OpenClaw's [Crabbox](https://github.com/openclaw/crabbox), so it can lease AWS machines without inbound SSH or public IPs.

## Let's build something

I'm always interested in meeting people working on agent infrastructure, memory, orchestration, developer tooling, or other practical AI systems. If any of that overlaps with what you're building, feel free to open a discussion or reach out.

## Around here you'll find

`OpenClaw` · `LangGraph` · `MCP` · `Python` · `TypeScript` · `AWS` · `Terraform` · `CI/CD`
