# Event-Driven Agentic Runtime Governance Layer

## Status

Reference architecture draft.

This page captures a vendor-neutral pattern for governing tool-using agents without embedding approval, policy, and audit logic directly inside each agent implementation.

## Thesis

> Every team that tries to solve agent approval at the agent code level creates a new compliance and operational liability with every developer that touches it.

As agentic systems move from demos to real operational use, they increasingly invoke tools that can affect repositories, cloud resources, production systems, customer records, messages, files, and money.

The control problem is not only whether an agent can call a tool. It is whether the surrounding system understands:

- who is requesting the action
- what is being requested
- which resource is affected
- the context in which the action is being requested
- the policy that applies
- whether a human decision is required
- how the decision is recorded and correlated

This reference architecture proposes an event-driven layer that externalizes those concerns from agent code.

## Pattern Summary

Agents publish action-intent events to an external governance layer before performing consequential actions.

The governance layer evaluates policy and emits decision events. Depending on the decision, the action may be auto-approved, auto-denied, routed for human approval, expired, or timed out.

The agent does not need to block its entire runtime loop. It can continue other useful work and resume the gated action when a decision event arrives.

```text
Agent Runtime
  publishes action intent
  receives decision event
  handles allow, deny, timeout, or expiry

Governance Layer
  evaluates policy
  manages approval lifecycle
  records audit evidence
  emits decision events
```

## Reference Diagram

The rendered GitHub Pages version includes the current diagram in [reference-architecture.html](reference-architecture.html).

At a high level:

```text
Agents / Tool Calls
        |
        | approveAction(event payload)
        v
Agentic Action Events Fabric
        |
        v
Policy Engine
        |
        +--> approval.auto-approved
        +--> approval.auto-denied
        +--> approval.hitl-waiting
        +--> approval.hitl-approved
        +--> approval.hitl-denied
        +--> approval.timeout
        +--> approval.expired
```

## Why Non-Blocking Matters

Many human-in-the-loop designs assume:

```text
agent requests approval -> agent waits -> all progress stops
```

That model is simple, but it is not always the right runtime behavior. Agents may have other independent work to continue:

- collecting more context
- running safe checks
- preparing a summary
- working on unrelated tasks
- waiting for several approvals in parallel
- moving to a different branch of a workflow

This pattern separates the gated action from the whole agent lifecycle:

```text
agent emits action intent -> gated action pauses -> agent continues where safe -> decision event resumes or cancels action
```

The governance layer controls the decision. The agent remains responsible for task execution and appropriate handling of the decision outcome.

## Event Payload Model

An action-intent event should describe the intended action in a way that policy, approval, audit, and downstream systems can understand.

Minimum useful shape:

```json
{
  "actor": {
    "type": "agent",
    "id": "release-agent"
  },
  "action": {
    "type": "git.push",
    "description": "Push release branch to origin"
  },
  "resource": {
    "type": "git_repository",
    "id": "acme/prod-api",
    "scope": "origin/main"
  },
  "context": {
    "run_id": "run_123",
    "task_id": "task_456",
    "environment": "production",
    "reason": "Prepare release candidate"
  },
  "metadata": {
    "correlation_id": "corr_789",
    "timestamp": "2026-05-30T12:00:00Z"
  }
}
```

## Core Concepts

### Actor

The identity requesting the action.

Examples:

- coding-agent
- release-agent
- support-agent
- remediation-agent
- human-on-behalf-of-agent
- scheduled automation

### Action

The operation being requested.

Examples:

- git.push
- github.merge_pr
- filesystem.delete
- kubernetes.apply
- slack.post_message
- deploy.promote
- browser.submit_form

### Resource

The thing affected by the action.

Examples:

- repository
- branch
- cloud account
- Kubernetes namespace
- customer record
- ticket
- filesystem path
- production deployment

### Context

The conditions under which the request is made.

Examples:

- task id
- run id
- environment
- current user
- incident id
- change window
- business reason
- model or agent version

### Metadata

Information needed for governance, audit, correlation, and replay.

Examples:

- correlation id
- timestamp
- trace id
- policy version
- tool version
- source runtime
- request origin

## Decision Events

The governance layer emits decision events that agents and tools can subscribe to.

Common decision event types:

```text
approval.auto-approved
approval.auto-denied
approval.hitl-waiting
approval.hitl-approved
approval.hitl-denied
approval.timeout
approval.expired
```

These events should be correlated to the original action-intent event.

Example:

```json
{
  "type": "approval.hitl-approved",
  "correlation_id": "corr_789",
  "decision": {
    "status": "approved",
    "decided_by": "user_456",
    "decided_at": "2026-05-30T12:03:11Z",
    "reason": "Release approved for staging promotion"
  },
  "policy": {
    "id": "production-change-policy",
    "version": "2026-05-30"
  }
}
```

## Responsibility Boundaries

The agent should own:

- planning
- task execution
- tool selection
- reacting to approvals and denials
- resuming or cancelling work
- explaining progress to the user

The governance layer should own:

- policy evaluation
- approval lifecycle
- human escalation
- audit evidence
- correlation
- policy versioning
- decision publication
- timeout and expiry behavior

The tool or API layer should own:

- actual execution
- input validation
- API-specific authorization
- idempotency where supported
- operation-specific errors

## Relationship To RBAC

Traditional RBAC usually asks:

```text
Can this identity call this endpoint?
```

Agentic RBAC needs additional context:

```text
Which agent is acting?
On whose behalf?
What task or run is this part of?
What resource is affected?
What is the side effect?
Is it reversible?
Was approval granted?
Is the agent trying to bypass a higher-level restriction through a lower-level tool?
```

For example, blocking `github.merge_pr` may not be enough if the agent can still run `git push origin main` through a shell tool.

This is why the governance layer benefits from semantic action and resource descriptions rather than endpoint names alone.

## Tool Effects

Function and tool schemas usually describe how to call a tool. They do not always describe what the tool can do to the world.

A tool effects layer can describe:

- external mutation
- production mutation
- destructive write
- credential access
- customer data access
- irreversible action
- retry safety
- reversibility
- dry-run support
- audit fields

Example:

```yaml
tool: github.merge_pr
effects:
  - source_code_change
  - external_mutation
  - production_path_possible
resource:
  type: git_repository
risk:
  reversible: hard
  retry_safe: false
controls:
  requires_approval_when:
    - repo in production_repositories
```

This allows policy to reason over effects, not just tool names:

```yaml
require_approval:
  - effect: production_mutation
  - effect: irreversible_action

block:
  - effect: credential_exfiltration_possible
```

## Ecosystem Positioning

This reference architecture is not intended to replace existing categories. It sits across them.

Relevant ecosystem areas include:

- agent runtimes and frameworks
- MCP servers and tool gateways
- API gateways
- policy engines
- human-in-the-loop systems
- guardrails
- agent observability
- behavioral regression testing
- audit and compliance evidence
- identity and access management
- workflow orchestration

Many existing tools cover parts of this space. The architectural point is the separation of concerns:

```text
Agent runtimes should not each embed their own governance model.
Policy and approval should not be trapped inside individual tools.
Audit should not be reconstructed from unstructured agent logs.
```

## Capability Model

A vendor-neutral capability view helps describe the layer without tying it to a specific product.

| Capability | Description |
|---|---|
| Action intent capture | Represents what the agent is trying to do before execution. |
| Policy evaluation | Decides whether an action is allowed, denied, or requires review. |
| Human approval lifecycle | Routes, records, expires, and resolves approval requests. |
| Event fabric | Publishes and subscribes to action and decision events. |
| Agent runtime adapter | Connects agent frameworks or custom agents to the governance layer. |
| Tool/API adapter | Maps tools and API operations to semantic actions and resources. |
| Audit evidence | Stores reconstructable decision evidence. |
| Correlation | Connects actions, decisions, traces, runs, tools, and outcomes. |
| Timeout and expiry | Defines behavior when decisions are not made in time. |
| Tool effects metadata | Describes side effects, risk, reversibility, and retry safety. |
| Runtime blocking | Prevents execution when policy denies or approval is absent. |
| Non-blocking resume | Lets agents continue safe work while gated actions wait. |

## Example Scenario

A release agent is asked to prepare and ship a service.

It can safely:

- inspect repository status
- run tests
- generate release notes
- open a pull request
- prepare a deployment plan

It cannot push to `main` or promote to production without approval.

Flow:

```text
1. Agent runs tests.
2. Agent prepares release notes.
3. Agent requests git.push to origin/main.
4. Governance layer evaluates policy.
5. Policy requires human approval for main branch mutation.
6. Agent receives approval.hitl-waiting.
7. Agent continues preparing deployment notes.
8. Human approves.
9. Governance layer emits approval.hitl-approved.
10. Agent resumes the gated git.push action.
11. Audit trail records the request, policy, approver, and outcome.
```

## What This Pattern Is Not

This pattern is not:

- a replacement for application RBAC
- a replacement for cloud IAM
- a replacement for API gateway authorization
- a complete compliance program
- a full agent framework
- a generic eval platform
- a prompt guardrail by itself

It complements those systems by externalizing runtime action governance for agents.

## Open Questions

Areas that need deeper exploration:

- What should a common action-intent schema look like?
- How should tool effects be declared and validated?
- How should policy engines reason over tool effects?
- How should approval events be represented across runtimes?
- How should agents safely resume after asynchronous approval?
- How should denial be communicated back into agent reasoning?
- How should approval bypass attempts be detected?
- Which parts should be standard, and which should remain implementation-specific?

## Design Principle

The central principle is:

> Function schemas tell agents how to call tools. Runtime governance tells systems whether those actions should happen.

The missing abstraction may be action intent: a portable way for agents to describe consequential actions before they execute them.
