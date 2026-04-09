# Session 1 — What Is Serena MCP and How to Set It Up in VS Code

> File-level AI tooling is a good start. Symbol-level tooling is where it becomes reliable.

**Duration:** ~1 hour
**Objectives covered:**
- Understand the problem Serena solves and why it matters at codebase scale
- Learn how Serena differs from standard AI file tools
- Install and configure Serena in VS Code using the Language Server backend
- Verify the setup and perform basic symbolic navigation tasks

---

## Opening: The Scale Problem

Imagine asking a colleague to refactor a method. They open the file, read it, make the change — done. Now imagine they've never seen the codebase before. They make the change, but they don't know which other files call that method, so they break two things they didn't touch. They search for the method name as a string, but it's referenced via an interface in three other places. They miss those too.

That's how most AI coding agents work today.

They operate on text. They search by pattern. They edit by line number. In a small project, this is fine. In a mature codebase — with interfaces, type hierarchies, indirect references, and hundreds of interdependent files — it becomes fragile, expensive, and unreliable.

Serena MCP solves this by giving the AI agent the same tools a human developer gets from an IDE: symbol search, type hierarchies, reference graphs, and symbol-level edits. Not text manipulation. Semantic understanding.

---

## Part 1 — What Is Serena? (15 min)

### The Core Idea

Serena describes itself as "the IDE for your coding agent." The analogy is exact.

When you use VS Code, you don't navigate your codebase by reading every file. You use *Go to Definition*, *Find All References*, *Rename Symbol*, *Peek Type Hierarchy*. These are language-aware operations — they understand the code structure, not just the text.

Serena exposes those same operations as MCP tools. Your AI agent can:

- **Find a symbol** — locate a class, function, or variable by name across the entire project
- **Read symbol outlines** — understand the structure of a file (all its classes, methods, and their signatures) without reading the full file
- **Trace references** — find every place a symbol is used, called, or imported
- **Inspect type hierarchies** — understand what a class inherits from and what implements an interface
- **Replace symbol bodies** — rewrite the implementation of a specific method without touching the surrounding code
- **Rename safely** — rename a symbol everywhere it is referenced, not just where the string matches

### Why This Matters: Token Efficiency and Reliability

There are two practical reasons this architecture beats file-based tooling:

**1. Token efficiency**

Reading a 300-line file to make a 3-line change is expensive. Symbol-level tools let the agent read only the symbol it needs — the method signature, the class body, the interface definition. This dramatically reduces the context window consumption per operation.

In large codebases, this is the difference between a session that works within context limits and one that burns tokens before it finishes.

**2. Reliability**

String search finds text. Symbol search finds code. When you rename a method, symbol renaming updates every call site — including indirect ones through interfaces, aliases, and dynamic dispatch patterns. String replacement misses these. It also creates false positives when the same word appears in comments, strings, and variable names.

Serena doesn't guess. It uses Language Server Protocol (LSP) — the same technology that powers VS Code's own IntelliSense — to understand code structure precisely.

### The Language Server Backend

By default, Serena uses open-source LSP implementations to power its symbol analysis. This supports **50+ programming languages**, including:

- JavaScript, TypeScript, Python, Go, Rust, C#, Java, Kotlin, Ruby, PHP, C/C++, Swift, and many more

This backend is completely free. No account. No subscription. No external API calls. The language analysis runs locally, on your machine.

### The JetBrains Backend (Optional)

For teams already using JetBrains IDEs (IntelliJ IDEA, PyCharm, WebStorm, GoLand, PhpStorm, Android Studio), Serena offers a paid JetBrains plugin that leverages JetBrains' own analysis engine instead of open-source language servers. It offers:

- External library indexing (understand third-party code, not just your own)
- Enhanced refactoring tools (move operations, inline refactoring)
- Improved performance on large projects
- No extra per-language configuration needed

For this session we use the **Language Server backend** — it works in VS Code, it is free, and it covers the vast majority of use cases.

---

## Part 2 — How Serena Fits Into VS Code (10 min)

### The Architecture

```
VS Code (with GitHub Copilot or Claude Code)
        ↓
  .vscode/mcp.json  ←  tells VS Code how to start the Serena MCP server
        ↓
  Serena MCP Server (runs locally via uvx)
        ↓
  Language Server Protocol (LSP)  ←  powers symbol analysis
        ↓
  Your codebase
```

The agent in VS Code talks to Serena via MCP. Serena talks to your codebase via LSP. You get the result — structured, symbol-accurate information — without leaving your editor.

### What Serena Does Not Do

It is worth being explicit about what Serena is *not*:

- It is **not** a code generation model — it provides tools, not answers
- It is **not** a replacement for the AI agent — it is a capability extension for it
- It is **not** cloud-dependent — all analysis runs locally
- It is **not** a test runner or build system — it is purely a code understanding and editing toolkit

Serena makes the AI agent smarter about your specific codebase. The agent still generates the code.

---

## Part 3 — Installing Serena (20 min)

### Step 1: Install `uv`

Serena runs via `uv`, a fast Python package manager. You do not need Python installed separately — `uv` manages its own Python versions.

**macOS / Linux:**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows (PowerShell):**

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Verify the installation:

```bash
uv --version
```

### Step 2: Initialise Serena

Run the Serena initialisation command. This sets up the global configuration at `~/.serena/serena_config.yml`:

```bash
uvx -p 3.13 --from git+https://github.com/oraios/serena serena init
```

This command:
- Pulls the Serena package from GitHub
- Runs the initialisation wizard
- Creates your global config at `~/.serena/serena_config.yml`

> **First run:** Serena will download language server packages for the languages in your project. This takes a few minutes the first time — subsequent starts are fast.

### Step 3: Configure Serena in VS Code

Create or open `.vscode/mcp.json` in your project root and add the Serena server:

```json
{
  "servers": {
    "oraios/serena": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "-p", "3.13",
        "--from", "git+https://github.com/oraios/serena",
        "serena", "start-mcp-server",
        "--context", "ide",
        "--project", "${workspaceFolder}"
      ]
    }
  }
}
```

**What the arguments mean:**

| Argument | Purpose |
|---|---|
| `-p 3.13` | Use Python 3.13 for the Serena process |
| `--from git+https://...` | Pull the latest Serena from GitHub |
| `start-mcp-server` | Start in MCP server mode |
| `--context ide` | Use the IDE context (reduces tool duplication with VS Code's own tools) |
| `--project ${workspaceFolder}` | Point Serena at your current project |

> **Windows note:** If you are on Windows and writing a path manually (not using `${workspaceFolder}`), use escaped backslashes: `"C:\\Users\\yourname\\projects\\myapp"`.

### Step 4: Increase the MCP Timeout (Recommended)

Serena can take a few seconds to initialise its language servers on first use. Add a timeout to your VS Code settings (`settings.json`) to prevent premature disconnects:

```json
{
  "mcp.timeoutMs": 30000
}
```

### Step 5: Verify the Connection

1. Open VS Code Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`)
2. Type **MCP: List Servers** — `oraios/serena` should appear as active
3. Open Copilot Chat or Claude and type:
   > *"Using Serena, list the top-level symbols in the main entry point file of this project."*

A successful response will return a structured outline of the file's classes, functions, and exports — not the raw file content.

### Step 6: Configure a Project (Optional but Recommended)

Serena can be given per-project configuration. Create a `.serena/` folder in your project root with a `project.yml` file:

```yaml
# .serena/project.yml
languages:
  - typescript   # or python, csharp, java, go — match your project

ignore_rules:
  - node_modules
  - dist
  - .next
```

This tells Serena which language servers to activate and which directories to exclude. For monorepos or multi-language projects, list all relevant languages.

---

## Part 4 — Basic Symbol Navigation Tasks (15 min)

These exercises familiarise you with Serena's core tools before the use-case session.

### Find a Symbol

> *"Using Serena, find the definition of the [ClassName or functionName] symbol in this project."*

The agent returns the file path, line number, and the symbol's full definition — without reading the entire file.

### Read a File Outline

> *"Using Serena, give me the outline of [filename]. List all classes, methods, and their signatures."*

Instead of returning all 400 lines of the file, Serena returns a structured summary: class names, method signatures, property names. You get the shape of the code without the noise.

### Find All References

> *"Using Serena, find all references to [methodName] across the project."*

Returns every call site — across all files — including indirect references through interfaces. This is the operation that makes safe refactoring possible.

### Explore a Type Hierarchy

> *"Using Serena, show me the type hierarchy for the [InterfaceName] interface. What classes implement it?"*

Returns the full implementation tree. Essential before modifying any shared abstraction.

---

## Part 5 — Understanding Contexts and Modes (5 min)

Serena's behaviour can be tuned without changing the configuration file. Two concepts matter here:

### Contexts

The `--context` flag in your `mcp.json` determines which set of tools Serena exposes. For VS Code:

```
--context ide
```

This reduces tool overlap with VS Code's own MCP tools. You only get the tools Serena uniquely provides — no duplicates, less noise in the agent's tool selection.

### Modes

Modes are composable behavioural switches. The defaults (`interactive` and `editing`) are appropriate for day-to-day use. Two worth knowing:

| Mode | When to use |
|---|---|
| `no-onboarding` | Skip the project onboarding step when switching to a project you've used before |
| `planning` | Ask Serena to focus on analysis rather than code modification — useful for exploration sessions |

Set modes via the `--mode` argument in `mcp.json`, or just ask the agent to switch at the start of a session.

---

## Wrap-Up: Before Session 2

1. Confirm Serena appears in **MCP: List Servers**
2. Run the file outline query on a real file in your current project
3. Run a symbol reference search on any function or class you know is used in multiple places
4. Note which queries feel slow (first-time language server startup) vs. fast (subsequent calls)

Those first calls are the baseline. In Session 2, we use Serena for the tasks where that baseline pays off.

---

## Discussion

- Which parts of your codebase do you find hardest to navigate today?
- Have you had an AI agent make a change that broke something it didn't know was related?
- What would you do differently if the AI agent had full symbol-level visibility of your codebase?
