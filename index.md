# Agentic Runtime Governance Reference Architecture

> Site version: [Open the GitHub Pages landing page](index.html).

A living, vendor-neutral reference architecture for event-driven, runtime-agnostic governance of tool-using agents.

The starting pattern is simple:

> Agents should not each become their own policy engine, approval workflow, and audit boundary.

Instead, agents publish action-intent events, continue useful work where possible, and receive policy or approval decisions asynchronously from an external runtime control layer.

## Reference Pages

- [Event-Driven Agentic Runtime Governance Layer](reference-architecture.md)

## Core Idea

Agentic systems increasingly act through tools, APIs, browsers, shells, repositories, cloud platforms, and enterprise workflows. As soon as agents can affect real systems, teams need a consistent answer to:

- Who is requesting the action?
- What action is being requested?
- What resource is affected?
- Under what context?
- What policy applies?
- Is human approval required?
- What evidence should be retained?

This reference architecture explores a non-blocking, event-driven pattern for answering those questions outside agent code.

## Architecture Lens

This work is not intended to define another agent framework. It is a reference model for the control plane around agents:

- action intent
- policy evaluation
- human-in-the-loop approval
- tool and API governance
- audit and correlation
- event-driven decisioning
- runtime-agnostic integration

The reference architecture can apply across agent runtimes, cloud platforms, coding agents, internal automations, and multi-agent systems.
