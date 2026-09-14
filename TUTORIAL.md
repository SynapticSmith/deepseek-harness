# DeepSeek Harness Tutorial and Explanation

Welcome! This guide is designed for developers who have zero prior knowledge of DeepSeek Harness. Whether you're trying to understand how it works or how to build your own plugins, this document covers everything from top to bottom.

---

## 1. Introduction: What is DeepSeek Harness?

DeepSeek Harness (`dsh`) is an open-source agent harness/framework built by DeepSeek AI. In simpler terms, it's a flexible software system designed to run, manage, and extend AI agents.

The core philosophy of DeepSeek Harness is: **Everything is a plugin.**

Unlike traditional software where the "core" is a giant, unchangeable monolith, DeepSeek Harness is built on top of a framework called **Cordis**. In Cordis, the system is just a collection of plugins talking to each other. The model adapter (how it talks to the AI), the tool registry (what the AI can do), the session log (memory), and even the loop that runs the AI agent itself—all of these are just plugins. If you don't like how one piece works, you can swap it out without touching the rest of the code.

### 1.1 Cordis: The Engine
To understand DeepSeek Harness, you must first understand **Cordis**.
Cordis is the foundational framework. Here are its main ideas:
- **Plugins:** A plugin is an object or function that provides a "Service".
- **Context:** A context (`ctx`) is a shared space where plugins live. Plugins don't import each other directly; instead, they ask the context for services (e.g., `ctx.tools`, `ctx.llm`).
- **Dependency Injection:** Plugins declare what they need (e.g., "I need `ctx.llm`"). Cordis waits to load the plugin until those needs are met.
- **Typed Events:** Plugins communicate by sending and listening to events (like `emit`, `waterfall`, or `parallel`).
- **Reversible Registrations:** Whenever a plugin adds a tool or listens to an event, it registers an "effect". If the plugin is unloaded, Cordis automatically undoes that effect.

---

## 2. System Architecture: How It Fits Together

When you run DeepSeek Harness, it boots up a "tree" of plugins.

### 2.1 Profiles and Bundles
- **Profile:** A named configuration (like `web` or `headless`) that decides which plugins to load.
- **Bundle:** A package of plugins. The base layer (`dsh-base`) loads the core tools, memory, and settings. Then, a profile like `web` adds the `dsh-web-app` bundle on top to provide a browser UI.

### 2.2 Core Services (Packages)
DeepSeek Harness provides several core services that plugins can interact with via the `ctx` (context):
- `ctx.sessions`: Manages the session log (the append-only memory of the conversation).
- `ctx.systemPrompt`: Assembles the system prompt that the AI model sees.
- `ctx.tools`: A registry of tools the AI can use (like reading files or running code).
- `ctx.agents` / `ctx.agentLoop`: Manages the lifecycle and execution of the AI agent.
- `ctx.llm`: Handles communicating with the actual Large Language Model.

### 2.3 The Agent Turn Flow (Lifecycle)
When a user sends a message, an "Agent Turn" begins. It follows a strict flow:
1. **Start Turn:** The system claims the user's input.
2. **Pre-step (`agent/pre-step`):** Plugins can inspect or block the input before the AI sees it.
3. **Assemble Prompt:** The system gathers the conversation history and available tools (`system-prompt/assemble`).
4. **LLM Request:** The system sends the prompt to the AI (`agent/request` -> `llm/stream`).
5. **Tool Execution:** If the AI decides to use a tool, it goes through a pipeline:
   - `tools/pre-execute`: Check if the tool is allowed.
   - `tools/execute`: Actually run the tool.
   - `tools/post-execute`: Modify or inspect the result.
6. **End Turn:** The result is saved to the session log, and the turn ends.

**Crucial Rule:** Everything the AI model sees *must* be recorded in the Session Log. The log is the absolute source of truth.

### 2.4 Capability Seams
A "Seam" is an interchangeable capability. For example, the framework has a "filesystem" seam (`ctx.fs`).
- A **Definition** declares the interface (e.g., `readFile`).
- A **Provider** implements it (e.g., a plugin that reads local files, or another plugin that reads from a remote server).
- A **Consumer** uses it (e.g., a tool that the AI uses).
Because of seams, you can swap out the local filesystem for a remote one without rewriting the AI tools.

---

## 3. Step-by-Step Tutorial: Running the Framework

Let's get DeepSeek Harness running on your machine.

### Step 1: Prerequisites
You must have **Node.js** installed on your computer.

### Step 2: Running via NPM (The Easy Way)
If you just want to run the web interface without modifying the source code, open your terminal and run:
```sh
npx @deepseek-ai/dsh web
```
This will start a local server. Open your web browser and navigate to `http://127.0.0.1:3080` to interact with the agent!

### Step 3: Running from Source (For Developers)
If you want to look at the code or build plugins, you should run it from source:
```sh
# Clone the repository
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness

# Install dependencies (requires pnpm)
pnpm install

# Build the project
pnpm run build

# Start the web interface
pnpm dsh web
```

---

## 4. Step-by-Step Tutorial: Creating a Basic Tool Plugin

Let's look at how to create a simple tool that the AI can use. We will use the `ctx.tools` service. We'll create a tool that calculates the length of a word.

### Understanding the Code

```typescript
import type { Context } from '@deepseek-ai/cordis'
import { defineTool } from '@deepseek-ai/dsh-tools'

// 1. We export an apply function. Cordis will call this when loading the plugin.
export function apply(ctx: Context) {

  // 2. We use ctx.tools.register to add our new tool to the system.
  ctx.tools.register(defineTool({
    // 3. Name and description (The AI reads this to know what the tool does)
    name: 'word_length_calculator',
    description: 'Calculates the number of characters in a given word.',

    // 4. Parameters: What inputs does the AI need to provide?
    parameters: {
      word: {
        type: 'string',
        required: true,
        description: 'The word to calculate the length of'
      },
    },

    // 5. Output schema: What format does this tool return?
    output: {
      schema: { type: 'number' }, // It returns a number
      // How should the UI render this result to the user?
      render: (_args, value) => [{ type: 'text', text: `The word length is ${value}` }],
    },

    // 6. The actual execution logic
    async execute(args, exec) {
      // args.word is guaranteed to be a string because of our parameters schema
      // exec.signal is an AbortSignal in case the system needs to cancel the tool

      const length = args.word.length;
      return length;
    },
  }))
}
```

### Breaking down the Tool Execution Pipeline
When the AI decides to call your `word_length_calculator`, it doesn't just run the `execute` function immediately. It goes through a strict pipeline:
1. **Pre-execute:** The system checks if the AI is allowed to run this tool. (Security plugins can block it here).
2. **Execute Wrapper:** The system wraps your execution to handle timeouts (e.g., if calculating takes too long) and metrics.
3. **Execute:** Your code (`return args.word.length`) runs.
4. **Post-execute:** Other plugins can inspect the result, or even replace it before the AI sees it.
5. **Result Notification:** A final `tools/result` event is fired so the UI can update.

### Code Mode vs Normal Mode
DeepSeek Harness supports a unique feature called **Code Mode**.
- In **Normal Mode**, tools are passed directly to the LLM via standard API function calling.
- In **Code Mode**, the LLM is only given *one* tool: `run_code`. The LLM writes a TypeScript or Python script inside `run_code`, and *that script* calls your `word_length_calculator`. The framework safely executes the script in a sandbox and returns the printed output to the LLM.

## 5. Summary
DeepSeek Harness is an incredibly modular system. By thinking in terms of **Context**, **Services**, and **Events**, you can hook into almost any part of the AI's lifecycle—from the moment the user hits "send", to the exact prompt sent to the model, to the tools it uses to interact with the world.
