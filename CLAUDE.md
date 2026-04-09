# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

A collection of AI mentoring and training sessions by Andre Rocha. Each session is a self-contained module — no build system, no code to compile or test. All content is Markdown, PDFs, and presentation files.

## Structure

Each session lives under `sessions/<session-name>/` and follows this layout:

```
sessions/<session-name>/
  README.md          # Session overview, learning objectives, prerequisites
  summary.md         # Optional condensed reference (used in ai-augmented-development)
  guides/            # Written session content — one .md file per session
  slides/            # Presentation files (.pdf, .md)
  resources/
    links.md         # Curated external references
```

## Sessions

| Folder | Topic |
|---|---|
| `ai-augmented-development` | Five-pillar framework (Gherkin contracts → guardrails → agentic execution → human feedback → E2E testing) |
| `the-silent-silo` | Cultural and team-dynamic effects of AI on software teams |
| `github-copilot-for-teams` | Practical GitHub Copilot adoption for development teams |
| `conways-law-ai` | How org communication structure affects enterprise AI strategy |
| `mcp-figma-pencil` | Connecting AI agents to Figma and Pencil.dev via MCP |
| `prompt-engineering-for-devs` | Prompt anatomy, chain-of-thought, few-shot, and team prompt libraries |
| `serena-mcp` | Symbol-level AI tooling via LSP — codebase navigation, safe renaming, and targeted refactoring at scale |

## Conventions

- All guides are written in British English (e.g. "practise", "organisation").
- Session guides are numbered sequentially: `session-01-...md`, `session-02-...md`.
- The root `README.md` table is the canonical index — update it when adding sessions or guides.
- License is CC BY 4.0; each session README includes a license footer referencing `../../LICENSE`.

## Adding a New Session

1. Create `sessions/<session-name>/` with the standard subfolder layout.
2. Add a `README.md` covering: overview, learning objectives, contents table, prerequisites, and license footer.
3. Add `.gitkeep` files to empty `guides/`, `slides/`, and `resources/` folders.
4. Register the session in the root `README.md` sessions table.
