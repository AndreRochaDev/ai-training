# MCP with Figma & Pencil.dev

> Connecting your AI coding agent directly to your design tools — so the gap between design and code disappears.

---

## Overview

Design and development have always lived in separate worlds. Designers work in Figma. Developers work in VS Code. The handoff between them is a ritual of screenshots, Slack messages, and lost context. This session changes that.

Using **Model Context Protocol (MCP)**, your AI agent inside VS Code gains direct, live access to Figma designs and Pencil.dev design files — letting it read, generate, and iterate on UI code with the actual design as its source of truth.

---

## What Is an MCP?

**MCP (Model Context Protocol)** is an open standard, introduced by Anthropic, that defines how AI agents connect to external tools and data sources.

Think of it as a universal plugin interface for AI. Instead of copy-pasting content into a chat window and hoping the AI understands, MCP lets the agent directly:

- **Read** structured data from external systems (Figma components, design tokens, file structures)
- **Execute actions** in those systems (create frames, update variables, inspect nodes)
- **Maintain context** across a session — the agent knows the current file, the selected component, the active design system

Without MCP, AI tools are isolated — they know only what you paste into them. With MCP, they become connected — they can see your design, your codebase, and the relationship between them simultaneously.

### Why MCP Matters

| Without MCP | With MCP |
|---|---|
| Copy a screenshot into chat | Agent reads the live Figma node directly |
| Describe the component to the AI | Agent inspects the actual component structure |
| Manually translate design tokens | Agent accesses token values from the source |
| Repeat context every session | Context is persistent and structured |
| AI guesses at your design system | AI knows your design system by name |

---

## What Is Figma?

**Figma** is the industry-standard collaborative design tool used by product designers, UX teams, and design systems teams. It is browser-based, real-time, and built around components, tokens, and structured layout.

For developers, Figma is typically a read-only reference — a place to inspect designs and copy values. With MCP, it becomes an active input to code generation.

### What the Figma MCP Exposes

- **Design context** — the full structure of any component or frame: layout, spacing, typography, colour
- **Component metadata** — names, variants, properties, and their design system relationships
- **Design tokens / variables** — colour, spacing, and typography values defined in the design system
- **Screenshots** — pixel-accurate renders of any node
- **Code Connect mappings** — links between Figma components and their codebase counterparts

> **In plain terms:** The Figma MCP lets your AI agent answer the question *"What does this component look like and how is it structured?"* without you having to tell it.

---

## What Is Pencil.dev?

**Pencil.dev** is a design tool purpose-built for generating and editing UI designs that are directly connected to code. Where Figma is designer-first, Pencil is developer-first — it operates on `.pen` files that encode design information in a way that maps directly to real UI components and layout structures.

Pencil integrates into VS Code as an extension, meaning design work happens directly inside the development environment — no context switch, no separate application.

### What the Pencil MCP Exposes

- **Editor state** — what file is open, what's selected, the current canvas context
- **Node inspection** — read any element's properties, layout, and style values
- **Design operations** — insert, copy, update, move, and delete nodes programmatically
- **Variables** — read and write design tokens defined in the Pencil file
- **Guidelines** — load design system rules and component usage patterns
- **Screenshots** — render any part of the canvas

> **In plain terms:** The Pencil MCP lets your AI agent not just read a design, but actively participate in creating and iterating one — inside the same tool you write code in.

---

## The Benefits of Using MCP with These Tools

### 1. Design Is the Source of Truth — Not a Screenshot

When the AI can read the actual Figma or Pencil file, it generates code against the real design — exact spacing values, exact colour tokens, exact component hierarchy. No translation layer, no approximation.

### 2. Design Systems Become Machine-Enforceable

Your design system lives in Figma and Pencil. With MCP, the AI knows it too. It can check whether a generated component uses the correct token, references the correct base component, and follows the correct layout pattern — automatically.

### 3. The Handoff Gap Closes

The most expensive moment in product development is the gap between a completed design and working code. MCP dramatically reduces that gap by letting the AI generate implementation-ready code directly from the live design file.

### 4. Iteration Becomes Collaborative

Instead of a designer changing a file and a developer re-implementing, the AI can detect the change in the Figma or Pencil file and propose the code update. Design and code stay in sync.

### 5. Context Travels With the Work

The AI doesn't forget what the design system looks like between sessions. MCP provides structured, persistent context — so every code generation decision is informed by the actual design constraints, not the developer's memory of them.

---

## Contents

| Type | File | Description |
|---|---|---|
| Guide | `guides/session-01-setup-and-basic-tasks.md` | Setting up MCP in VS Code and performing basic tasks with Figma and Pencil |
| Guide | `guides/session-02-real-world-use-cases.md` | Common design-to-code problems and how MCP solves them |
| Slides | `slides/` | Presentation files used during the session |
| Resources | `resources/links.md` | Official docs, tool links, and further reading |

---

## Prerequisites

- VS Code installed
- GitHub Copilot or Claude (via Claude Code) active in VS Code
- A Figma account (free tier is sufficient for exercises)
- Node.js installed (required for MCP server setup)
- Basic familiarity with React or a component-based frontend framework

---

## License

[CC BY 4.0](../../LICENSE) — Andre Rocha
