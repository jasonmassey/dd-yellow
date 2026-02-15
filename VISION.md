# DD Yellow — The Context Layer

> Make any agent smarter about your codebase.

## What It Is

DD Yellow is the institutional memory for software projects. It captures architecture decisions, failure patterns, code conventions, and team knowledge — then makes that context available to any AI agent working on the codebase, regardless of which tool drives the session.

## The Problem

Every AI coding session starts from near-zero. The agent reads your README, maybe a rules file, and guesses at everything else. It doesn't know that you migrated from REST to GraphQL last month. It doesn't know the auth module is fragile. It doesn't know that the last three agents who touched the payment flow all hit the same race condition.

This knowledge exists — in Slack threads, PR reviews, postmortems, and developers' heads. But it's never structured, never accumulated, and never injected into agent context.

## The Insight

The bottleneck for AI agent quality isn't model capability — it's context. A mediocre model with rich project context outperforms a frontier model guessing blind. DD Yellow is the system that captures, structures, and delivers that context.

## Core Loop

```
Work happens → Knowledge captured (auto + manual) →
Structured & indexed → Agent session starts →
Relevant context injected → Better output →
New learnings captured → Loop compounds
```

## Key Capabilities

### 1. Knowledge Capture
- **Manual entries**: Architecture decisions, conventions, gotchas — written by humans
- **Failure mining**: Automatically extract lessons from failed agent runs
- **PR archaeology**: Distill patterns from merged PRs and code reviews
- **Session summaries**: Compress agent session transcripts into reusable context

### 2. Context Structure
- Project-scoped memory (per-repo knowledge)
- Cross-project memory (org-level patterns and preferences)
- Typed knowledge categories: architecture, conventions, failures, dependencies, patterns
- Temporal awareness: what's current vs. what's historical

### 3. Context Delivery
- **CLAUDE.md generation**: Auto-generate and maintain rules files from structured memory
- **Agent context building**: Synthesize relevant context for a specific task
- **MCP server**: Expose project memory as a tool any agent can query
- **API access**: Any tool, any workflow, same memory

### 4. Compounding Intelligence
- Agents that fail leave breadcrumbs for the next attempt
- Patterns detected across multiple sessions get promoted to conventions
- Stale knowledge detected and flagged for review
- Knowledge graph of how concepts relate across the codebase

## What DD Yellow Is NOT

- **Not an agent.** It doesn't write code. It makes agents that write code better.
- **Not a documentation tool.** Confluence is for human docs. DD Yellow is for machine-consumable project context.
- **Not a RAG system.** It's not vector search over your codebase. It's curated, structured knowledge that's always relevant.

## Architecture (Shared Platform)

DD Yellow is a focused frontend on the dev-dash platform API. The memory system, context builder, and agent infrastructure are shared.

```
┌──────────────┐     ┌──────────────────────┐
│  DD Yellow   │────▶│   dev-dash server    │
│   (Vercel)   │     │    (Railway API)     │
└──────────────┘     └──────────────────────┘
                              │
                    ┌─────────┼──────────┐
                    ▼         ▼          ▼
               ┌────────┐ ┌────────┐ ┌───────┐
               │ Memory │ │Context │ │  MCP  │
               │  Store │ │Builder │ │Server │
               └────────┘ └────────┘ └───────┘
                    ▲         │
                    │         ▼
               ┌────────┐ ┌──────────────┐
               │Failure │ │ Claude Code  │
               │Mining  │ │ Cursor, etc. │
               └────────┘ └──────────────┘
```

## Target User

A developer or team that uses AI coding tools daily and is frustrated by how much context they have to re-explain every session. They want their agents to "just know" how the project works.

## Success Metric

Reduction in agent failures caused by missing context. Time saved not re-explaining project conventions.

## Implementation Priorities

1. **Memory explorer** — browse, edit, and organize project knowledge
2. **Context preview** — see exactly what context an agent would receive for a given task
3. **Failure-to-knowledge pipeline** — one-click "learn from this failure"
4. **CLAUDE.md sync** — generate and push rules files from structured memory
5. **MCP server endpoint** — expose memory as a tool for external agents
