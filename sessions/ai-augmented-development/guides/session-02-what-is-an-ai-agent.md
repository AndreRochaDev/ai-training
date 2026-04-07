# Session 2 — Fundamentals: What Exactly Is an AI Agent?

> Before we build systems around AI Agents, we need to understand what they actually are — and what they are not.

---

## Opening Reality Check

Most people who use AI tools daily have a fuzzy mental model of what's happening under the hood. That fuzziness doesn't matter much when you're writing a cover letter. It matters *a lot* when you're letting AI write production code.

> **You cannot supervise what you don't understand.**

---

## Chatbot vs. Agent — The Critical Distinction

These terms get used interchangeably. They shouldn't be.

| | Chatbot | AI Agent |
|---|---|---|
| **Nature** | Passive text generator | Active, goal-oriented system |
| **Input** | Your prompt | Your goal + tools + context |
| **Output** | Text response | Actions taken in the world |
| **Feedback loop** | None — it answers and stops | Observes results, replans, retries |
| **Example** | "Explain this function" | "Implement this feature end-to-end" |

A chatbot responds. An Agent **acts**.

When you ask a chatbot to write a service, it gives you text.
When you give an Agent a task, it reads your codebase, writes files, runs tests, and fixes failures — autonomously.

---

## The Agent's Mental Model

An Agent reasons through a continuous loop:

```
Observe → Think → Act → Observe → Think → Act → ...
```

1. **Observe** — Read the available context (files, rules, test results, error messages)
2. **Think** — Reason about what step to take next given the goal and constraints
3. **Act** — Execute: write code, run a command, call an API, ask a clarifying question
4. **Observe** — Read the result of the action and update its understanding

This loop continues until the goal is met — or the Agent determines it cannot proceed.

---

## The Agent's Toolkit

An Agent's capabilities come from two sources:

### Skills (Executable Functions)
Discrete capabilities the Agent can invoke:
- Read a file
- Write a file
- Run a terminal command
- Call an API
- Search the codebase

### MCPs (Master Control Programs / Context)
Structured context the Agent loads before acting:
- Project-level rules (your guardrails)
- Coding standards
- Architecture decisions
- Tool configurations

> Think of **Skills** as the Agent's hands, and **MCPs** as its training and institutional memory.

---

## Why This Matters for Our Workflow

Here's the insight that the whole course builds on:

**An Agent is only as good as its context and constraints.**

A chatbot with a bad prompt gives you a bad answer — you notice immediately.

An Agent with bad context writes 500 lines of non-compliant code — and you might not notice until production.

This is why we invest heavily in **what we give the Agent before it starts working:**

- Precise requirements (Requisite 1)
- Non-negotiable rules (Requisite 2)

The Agent's execution loop (Requisite 3) only works well if those inputs are solid.

---

## A Useful Mental Model

Think of an AI Agent like a **very fast, very literal new hire**.

- They are extremely capable of executing instructions
- They will do *exactly* what you say — including the wrong thing if you're vague
- They don't have your company's institutional memory unless you give it to them
- They won't push back on a bad decision unless you've trained them to
- Every mistake they make is an opportunity to improve the onboarding process

Your job is not to watch the new hire constantly. Your job is to write documentation so good that they cannot fail.

---

## Common Misconceptions

**"The Agent understands my codebase."**
It has context — not understanding. It reads what you give it. It cannot infer what you don't provide.

**"If it passes tests, it's correct."**
It might pass tests and still violate your architecture. Tests verify behavior. Guardrails verify structure.

**"Agents are unpredictable."**
Agents are *predictably responsive to their inputs*. Unpredictability is a symptom of vague context or missing rules — not an inherent property.

---

## Take-Away From This Session

An AI Agent is a **powerful execution engine** — not a decision-maker.

Your architecture decisions, your security standards, your quality bar — these are human responsibilities. The Agent's job is to implement them **faster and more consistently** than any human could alone.

The rest of this course is about how to make that actually work.

---

## Discussion

- What's the most complex task you've delegated to an AI tool? How much context did you give it first?
- What would an Agent need to know about your current project to be genuinely useful — not just fast?
