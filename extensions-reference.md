# DeepSeek Harness Extension & Modification Reference

DeepSeek Harness (`dsh`) uses an architecture based on the Cordis framework, where everything is a plugin. This document exhaustively catalogs all available extension points, hooks, injected context services, and capabilities that you can extend or modify.

## Context Services (Capabilities & Dependencies)

When authoring a plugin, these are the core capabilities registered on the shared context object (`ctx`). Adding a provider for a missing capability, or overriding an existing one, is the primary way to extend `dsh`.

- `ctx.agents`: The live agent registry and manager (`ctx.agents.get(sessionId)`).
- `ctx.agentLoop`: The driver implementing the `Agent` interface. Replace this to provide an entirely custom agent execution loop.
- `ctx.commands`: Human commands registry (`ctx.commands.register(...)`). Dispatches commands without taking up a model turn.
- `ctx.fs`: The filesystem provider seam. Re-implement this to point `dsh` tools at a virtual filesystem or remote sandbox.
- `ctx.goals`: Manage a same-session objective via `ctx.goals`.
- `ctx.jobs`: Register and manage background work via `ctx.jobs.register(...)`.
- `ctx.llm`: The model adapter seam (`ctx.llm.registerAdapter(...)`). Used to add new model providers to the system.
- `ctx.sandbox`: Confine spawned processes. Register a backend here to wrap `argv` before spawning (e.g. for E2B).
- `ctx.sessions`: The append-only `SessionEvent` log and in-memory store. You can fork live sessions using `ctx.sessions.fork(...)`.
- `ctx.sessionTitle`: Register the sole provider for auto-generating session titles.
- `ctx.shell`: Add shell execution capabilities. (The local shell spawns through `ctx.subprocess`).
- `ctx.subprocess`: Low-level subprocess spawning.
- `ctx.systemPrompt`: Assemble prompt sections and tool schemas via `ctx.systemPrompt.registerSection(...)`.
- `ctx.terminals`: Add persistent terminal execution backends.
- `ctx.tools`: The scoped tool registry and guarded execution pipeline (`ctx.tools.define(...)`). Add new model-facing capabilities here.
- `ctx.workflow`: The workflow execution engine.


## Extension Point Events (Lifecycles & Hooks)

The event system is the main control flow inversion mechanism. You can intercept or observe execution at these key lifecycle hooks using `ctx.on('event-name', callback)`. Events are dispatched using parallel, emit, serial, or waterfall strategies.

### Turn and Step Lifecycle Events (Agent Extension Points)
These domain-specific events are essential for modifying agent behavior.
- `agent/pre-step` (Waterfall): Intercept or rewrite messages before the model sees them. Can reject messages to skip a step.
- `agent/request` (Waterfall): Intercept the LLM request configuration. Usually routes to `llm/stream`.
- `agent/request-error` (Waterfall): Intercept and handle model request errors, enabling custom retry behavior.
- `llm/stream` (Waterfall): Intercept the model inference stream itself.
- `tools/pre-execute` (Waterfall): Hook before a tool is executed.
- `tools/execute` (Waterfall): Intercept and replace tool execution logic.
- `tools/post-execute` (Waterfall): Modify the resulting output of a tool.
- `agent/turn-stopping` (Serial): Allows plugins to gracefully halt a multi-step turn, or object to the turn closing by injecting new context to keep it going.

### Additional Agent Events
- `agent/created`, `agent/disposed`, `agent/error`
- `agent/status`: Observe agent status flips (`idle` ⇄ `running`).
- `agent/inbox/inserted`, `agent/inbox/claimed`, `agent/inbox/discarded`: Observe message queue operations.
- `agent/session-start`
- `agent-loop/config-start-failed`
- `agent-preset/selected`

### Core Framework and Subsystem Events
- `approval/request`
- `command/executed`, `commands/change`
- `connection/reset`
- `cordis/dynamic-package`, `cordis/dynamic-retract`
- `cordis/inspect-query`, `cordis/inspect-query-resolved`
- `cordis/request-run`, `cordis/request-run-resolved`
- `credentials/updated`
- `domain/changed`
- `fs/edit-intent`, `fs/observed`, `fs/write-intent`
- `goal/changed`
- `llm/adapters-updated`
- `locale/change`, `theme/change`
- `session/created`, `session/disposed`, `session/flush`
- `session-telemetry/record`
- `settings/document-updated`, `settings/updated`
- `skills/change`
- `slots/changed`
- `system-prompt/assemble`, `system-prompt/change`
- `tools/change`, `tools/code-dispatch-log`, `tools/result`

### Workflow and Subagent Events
- `subagent/start`, `subagent/end`
- `subagent/provider-added`, `subagent/provider-removed`
- `workflow/agent-start`, `workflow/agent-end`
- `workflow/start`, `workflow/phase`, `workflow/log`, `workflow/end`

## Session Events (Durable Log)

Session events are durable facts appended to a session log. They represent the source of truth for the model's context. Anything the model sees must be reconstructable from the log.

- `turn/start`, `turn/end`
- `step/start`, `step/end`
- `user/message`
- `assistant/message`, `assistant/chunk`
- `tool/call`, `tool/result`
- `system/message`, `system/notification`
- `error`

To introduce new model-visible state, you must extend `SessionEventMap` and render it from the event log.

## UI Extension Points (Client/Browser)

The web interface is modular and allows extensions to register custom UI nodes.

- **Conversation Nodes**: Register a `ConversationNodeDefinition` and a renderer to create custom chat bubbles (e.g. for a custom tool, rendering an interactive component instead of a raw JSON blob).
- **UI Slots**: The application exposes named UI slots that plugins can contribute React components to using `ctx.slots.define('slot-name')` and `ctx.slots.inject('slot-name', component)`.

## Profiles and Bundles

A running `dsh` is a plugin tree composed at boot from ordered layers.

- A **profile** is a named composition stored in the Harness home.
- A **bundle** is a distribution format for Cordis config rows and the code they mount.
- You can extend `dsh` by authoring a `cordis.patch.yml` file to patch or overlay configurations for an existing profile, replacing core configuration rows dynamically without needing to fork the repository.

## Examples of Extensions

### 1. Adding a Custom Tool
To add a tool that the model can call, you define it on the `ctx.tools` registry. It automatically joins prompt assembly.

```typescript
import { Context } from '@deepseek-ai/cordis'
import { z } from 'zod'

export function apply(ctx: Context) {
  ctx.tools.define({
    id: 'my-custom-tool',
    description: 'Fetch the current weather for a location.',
    schema: z.object({
      location: z.string().describe('The city and state, e.g. San Francisco, CA'),
    }),
    execute: async (args, toolCtx) => {
      // Your custom logic here
      const weather = await fetchWeatherFromAPI(args.location);
      return {
        text: `The weather in ${args.location} is ${weather}.`
      };
    }
  })
}
```

### 2. Intercepting Turn Lifecycle (Turn Stopping)
You can inject a custom goal-checking mechanism that prevents the model turn from stopping until a specific objective is met.

```typescript
import { Context } from '@deepseek-ai/cordis'

export function apply(ctx: Context) {
  ctx.on('agent/turn-stopping', async ({ agent, turn }) => {
    const isGoalMet = checkCustomGoal(agent.sessionId);
    if (!isGoalMet) {
      // Steer the agent to keep it running
      await agent.steer({
        role: 'user',
        content: 'Please double-check the final requirements before we stop.'
      });
    }
  });
}
```

### 3. Rendering a Custom UI Node (Frontend)
If you created a specialized tool (e.g. `weather-tool`), you can render its output with a custom React component instead of a JSON bubble in the web app.

```tsx
import { Context } from '@deepseek-ai/cordis'
import { defineConversationNode } from '@deepseek-ai/dsh-client-ui'

export function apply(ctx: Context) {
  const WeatherNode = defineConversationNode({
    type: 'tool/result',
    matcher: (node) => node.toolId === 'my-custom-tool',
    renderer: ({ node }) => {
      // node.data contains the result returned by your tool's execute()
      return (
        <div className="weather-widget">
          <h3>Weather Result</h3>
          <p>{node.data.text}</p>
        </div>
      );
    }
  });

  ctx.slots.inject('conversation/node', WeatherNode);
}
```
