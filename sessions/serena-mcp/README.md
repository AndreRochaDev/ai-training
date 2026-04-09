# Serena MCP

> Your AI coding agent finally understands your codebase — not just your files.

---

## Overview

Most AI coding tools work at the file level. They read code as text, search by pattern, and edit by line number. For small scripts, this works fine. For real codebases — with hundreds of files, complex dependency graphs, and deep architectural conventions — it breaks down quickly.

Serena MCP changes the unit of analysis from *lines* to *symbols*. Instead of reading entire files and searching by string, your AI agent navigates the codebase semantically — finding definitions, tracing references, understanding type hierarchies, and making changes at the symbol level. The result is faster, cheaper, and significantly more reliable AI-assisted development at scale.

This session introduces Serena, explains how it connects to VS Code via MCP, and walks through the use cases where it delivers the most value.

---

## Learning Objectives

By the end of this session, attendees will be able to:

- Understand what Serena MCP is and why symbol-level tooling matters
- Install and configure Serena in VS Code for a real project
- Understand the difference between the Language Server and JetBrains backends
- Apply Serena to common large-codebase challenges: navigation, refactoring, and feature implementation
- Structure prompts that leverage Serena's symbolic tools effectively

---

## Contents

| Type | File | Description |
|---|---|---|
| Guide | `guides/session-01-what-is-serena-and-setup.md` | What Serena is, how it works, and how to install and configure it in VS Code |
| Guide | `guides/session-02-common-use-cases.md` | Real-world problems Serena solves — navigation, refactoring, onboarding, and more |
| Resources | `resources/links.md` | Official docs, tool links, and further reading |

---

## Prerequisites

- VS Code installed
- GitHub Copilot or Claude (via Claude Code) active in VS Code
- `uv` installed — the Python package manager Serena uses (`pip install uv` or via the [uv installer](https://docs.astral.sh/uv/getting-started/installation/))
- Node.js installed (required for language server support)
- Basic familiarity with a terminal

---

## License

[CC BY 4.0](../../LICENSE) — Andre Rocha
