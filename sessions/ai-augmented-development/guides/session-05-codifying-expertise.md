# Session 5 — Pillar 2: Codifying Expertise into Guardrails

> *The Rules Layer* — Your architecture lives in your senior developers' heads. That's a single point of failure. Let's fix it.

---

## The Hidden Knowledge Problem

Every engineering team has unwritten rules. Things every senior knows, but nobody documented:

- *"We don't use raw SQL — ever. Use EF Core."*
- *"All API endpoints need auth middleware, even the simple ones."*
- *"Services call repositories. Controllers call services. That's the law."*
- *"Every component needs an aria-label. Accessibility is non-negotiable."*

These rules exist because someone got burned. A security incident, a production outage, a painful code review. The knowledge is earned.

The problem: **a new developer — or an AI Agent — doesn't have that scar tissue.** They'll make the same mistakes unless the rules are explicit.

Guardrails are how we make the implicit explicit.

---

## What Guardrails Actually Are

Guardrails are a **structured rule file** that the Agent loads before it begins any task.

Think of it as a pre-emptive static analysis tool — but one that knows your team's specific standards, not just generic best practices.

They are non-negotiable. The Agent does not get to be creative within them. Compliance is the baseline, not a goal.

---

## Backend Guardrails (.NET Focus)

### Data Access

| Rule | Standard | Why |
|---|---|---|
| **ORM Required** | Mandatory Entity Framework Core for all DB interactions | Prevents SQL injection; enforces consistency across all data transactions |
| **Raw SQL Forbidden** | No raw SQL, inline queries, or string-concatenated queries — ever | A single raw SQL line can undo all other security measures |

> **Take:** This is one of those rules that feels obvious until you see the AI write raw SQL because it's "simpler for this case." It will always find a reason. The guardrail removes the option.

---

### Security

| Rule | Standard | Why |
|---|---|---|
| **Auth Middleware** | Every API endpoint generated with boilerplate authentication middleware | Security is never missed, regardless of feature simplicity |
| **JWT Validation** | Appropriate authorization checks on every protected route | Foundational security that cannot be an afterthought |

> **Take:** The Agent optimizes for completing the task. "This is just an internal endpoint" is exactly the kind of reasoning that creates vulnerabilities. The rule prevents the reasoning.

---

### Testing

| Rule | Standard | Why |
|---|---|---|
| **Minimum Coverage** | 80% test coverage via unit + integration tests | Forces the Agent to generate testable code from the start |
| **Tests Generated Concurrently** | Tests written alongside the code, not after | Prevents the "I'll add tests later" antipattern |

> **Take:** 80% is the floor, not the target. But having a floor the Agent cannot go below is what matters. An untestable design is usually a bad design — the coverage requirement surfaces that early.

---

### Architecture

| Rule | Standard | Why |
|---|---|---|
| **Layered Architecture** | `services` only call `repositories`; `controllers` only call `services` | Enforces separation of concerns; prevents spaghetti logic |
| **Async by Default** | Async methods where I/O is involved | Scalability built in, not bolted on |
| **Explicit Types** | No `var` in C# — explicit type declarations required | Clarity and readability in code review and maintenance |

---

### Redundancy Over Reusability

| Rule | Standard | Why |
|---|---|---|
| **Avoid Generic Abstractions** | Write explicit, purpose-specific code rather than reusable utilities | Makes PRs easier to review; improves confidence and ownership; aids onboarding |

> **Take:** This is counterintuitive to how most developers are trained. DRY (Don't Repeat Yourself) is a good principle for humans — but for AI-generated code it often creates unnecessary complexity. A service that does one thing clearly is worth more than a generic utility that does many things opaquely.

---

## Frontend Guardrails (React & UX Focus)

| Rule | Standard | Why |
|---|---|---|
| **Design System Compliance** | All components must use Design System tokens and components | Visual consistency; prevents styling drift |
| **Functional Components Only** | No class components | Modern React patterns; better hook compatibility |
| **Accessibility Required** | All interactive elements must have `aria-label` or `aria-labelledby` | A11y is a baseline, not a feature |
| **No Inline Styles** | Styling via Tailwind classes or CSS modules only | Enforces Design System and enables visual regression testing in Pillar 5 |

---

## The MCP: Context7 Integration

Guardrails work best when the Agent also has access to up-to-date documentation. Context7 MCPs allow the Agent to pull current library documentation — ensuring it doesn't implement against outdated API patterns.

> **Take:** This is particularly important for fast-moving libraries like React, where patterns from 2022 are already outdated. Guardrails define your rules; MCPs ensure the Agent's tool knowledge is current.

---

## Writing Good Guardrails

A well-written guardrail has three parts:

1. **The rule** — what must (or must not) be done
2. **The rationale** — why this rule exists (this matters more than you think)
3. **An example** — what compliance looks like in practice

Example:
```
RULE: All API endpoints must use the [Authorize] attribute or explicit [AllowAnonymous].
RATIONALE: Prevents accidental exposure of authenticated resources if an endpoint is added without security review.
EXAMPLE:
  ✅ [HttpGet("data"), Authorize]
  ✅ [HttpGet("health"), AllowAnonymous]
  ❌ [HttpGet("data")] // no auth annotation — will be flagged
```

Guardrails without rationale are rules without authority. The Agent follows them, but a human reviewing the rule won't understand whether an edge case is covered.

---

## Guardrails Are Living Documents

Guardrails start from your current best practices. They evolve through Pillar 4 (the Human-in-the-Loop feedback loop). Every time the Agent makes a mistake and a human fixes it, a new guardrail is born.

Over time, your guardrail file becomes the most accurate, up-to-date encoding of your team's engineering wisdom — automatically updated by the process of working.

---

## Take-Away From This Session

Your guardrails are worth as much as the expertise of the people who wrote them.

> If a senior developer would catch it in a code review, it belongs in a guardrail.

The goal is to offload the *mechanical* parts of code review — syntax, style, security patterns — to the Agent. Human reviewers should be focused on architecture, intent, and business logic.

---

## Hands-On

List 5 rules your team enforces in code review that aren't written down anywhere.

For each one:
- Write the rule in one sentence
- Write the rationale in one sentence
- Write a compliant and non-compliant example

Congratulations — you've started your guardrail file.

---

## Discussion

- What's a rule your team enforces that new developers always get wrong at first?
- What's the most expensive mistake that a guardrail could have prevented in the last year?
