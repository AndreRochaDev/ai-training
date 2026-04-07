# Session 1 — Setting Up Copilot for Your Team (and Not Shooting Yourself in the Foot)

> Individual adoption is easy. Team adoption is a different problem entirely.

**Duration:** ~1 hour
**Objectives covered:**
- Set up and configure GitHub Copilot for a development team
- Establish shared guidelines for effective and responsible use
- Use Copilot confidently across core development tasks: code generation, tests, docs

---

## Opening Question

> *"How many of you are already using Copilot?"*
> *"How many of your teams have agreed on how to use it?"*

That gap — between individual usage and team-level alignment — is where most of the problems live.

When one developer uses Copilot differently from another, you get codebases where the AI-assisted sections look and behave inconsistently. You get PRs where nobody is sure what was generated vs. written. You get a team that's moving fast in different directions.

This session is about getting alignment before the inconsistency compounds.

---

## Part 1 — What Copilot Actually Is (15 min)

Before configuring anything, everyone on the team needs the same mental model.

### Copilot Is Not Magic

Copilot is a **code completion and generation tool** powered by a large language model trained on public code. It:

- Predicts what you're likely to write next, given context
- Generates code from natural language descriptions in comments or chat
- Has no knowledge of your codebase beyond what's currently in its context window
- Has no memory between sessions

> **Take:** The most common Copilot disappointment comes from expecting it to "know" your project. It doesn't — unless you give it context. Everything Copilot produces is a function of what it can currently see. The better your context, the better your output.

### What It's Good At

- Boilerplate and repetitive patterns (DTOs, CRUD operations, test stubs)
- Translating a clear intent into idiomatic code
- Writing tests for well-defined functions
- Summarising and documenting code it can see

### What It's Not Good At

- Making architectural decisions (it will make them, just not yours)
- Understanding constraints it wasn't told about
- Knowing your team's standards unless they're explicitly provided
- Being consistent across sessions without persistent context

### The Fundamental Rule

> **You are responsible for every line in the PR. If Copilot wrote it, you still own it.**

This is not a caveat — it's the operating principle. Copilot is a tool that accelerates your work. The judgment, the standards, the accountability: those remain with the developer.

---

## Part 2 — Setting Up for a Team (20 min)

Individual setup takes 5 minutes. Team setup requires deliberate decisions.

### Licences and Access

**GitHub Copilot for Business / Enterprise** gives organisation admins:
- Centralised licence management
- Policy controls (what Copilot can and cannot do)
- Usage data and metrics via the Copilot Metrics API
- Content exclusion — preventing Copilot from using specific files or repos as context

> **Take:** If you're rolling out to a team, use the org-level plan. The individual plan has no controls, no metrics, and no content exclusion. You need visibility into how the tool is being used before you can improve adoption.

### IDE Configuration

Copilot works across VS Code and JetBrains IDEs. Standardise your team on:

1. **Extension version** — pin to a stable release to avoid mid-sprint behaviour changes
2. **Keyboard shortcuts** — agree on accept/reject bindings so muscle memory is consistent across the team
3. **Inline vs. Chat** — establish when to use each (covered below)

### Content Exclusion — What Not to Share

Before enabling Copilot broadly, decide what files should be excluded from Copilot's context:

```yaml
# .github/copilot-exclusions.yml (example)
paths:
  - "**/*.env"
  - "**/secrets/**"
  - "**/certs/**"
  - "infrastructure/terraform/**"   # if infra should stay separate
```

> **Take:** Content exclusion is often an afterthought. It shouldn't be. Sensitive configuration, credential files, and proprietary business logic that shouldn't leave your environment belong on the exclusion list before anyone opens the IDE with Copilot enabled.

### Inline Suggestions vs. Copilot Chat — When to Use Which

| Situation | Use |
|---|---|
| Writing implementation code with clear intent | **Inline suggestions** |
| Generating a full function from a description | **Copilot Chat** (`/explain`, `/fix`, `/doc`) |
| Understanding unfamiliar code | **Chat: `/explain`** |
| Writing tests for an existing function | **Chat: `/tests`** |
| Code review assistance | **Chat in the PR / review context** |
| Architectural questions | **Neither — use a human** |

---

## Part 3 — Responsible Use: The Team Agreement (15 min)

A team without a shared agreement will develop inconsistent habits. This doesn't need to be a lengthy policy document — it needs to be clear, practical, and short enough that people actually read it.

### The Core Agreement (Minimum Viable Policy)

Write these down. Put them in your team wiki. Reference them in onboarding.

**1. Always review what Copilot generates.**
Accept suggestions deliberately, not out of habit. Tab-to-accept without reading is how bugs get introduced at scale.

**2. Copilot doesn't know your standards — yet.**
Until you've configured custom instructions (Session 2), Copilot will generate generic, idiomatic code. It may not match your architecture, naming conventions, or security patterns. Catch this in review.

**3. Sensitive context stays out.**
Don't paste credentials, PII, or confidential business logic into Copilot Chat. Treat it like a conversation that could be logged.

**4. Generated code requires the same review bar as human-written code.**
There's a psychological tendency to review AI-generated code more leniently ("the AI checked it"). Resist this. The review bar doesn't change because the author was a machine.

**5. If you're unsure what code does, don't ship it.**
Copilot can generate plausible-looking code that is subtly wrong. If you can't explain what a generated block does, that's a signal to understand it before it merges.

---

## Part 4 — Using Copilot Across Core Tasks (10 min)

### Code Generation

The most effective pattern: **intent-first comments**.

```python
# Calculate the discount price for a product.
# Apply 10% discount if quantity > 10, 20% if quantity > 50.
# Return original price if no discount applies.
def calculate_discounted_price(price: float, quantity: int) -> float:
```

The more specific the comment, the more accurate the suggestion. Vague comments produce vague code.

> **Take:** The discipline of writing a precise intent comment before letting Copilot complete is also good engineering practice — it forces you to know what you want before you write it. Teams that adopt this habit find that Copilot makes their thinking more precise, not just faster.

### Test Generation

Copilot is strongest at generating tests for well-scoped functions. The workflow:

1. Write (or have the function already written)
2. Open Copilot Chat
3. Type `/tests` — or: `"Write unit tests for this function covering happy path and edge cases"`
4. Review: does it test what matters? Does it cover failure modes?

> **Take:** Copilot tends to generate happy-path tests by default. Always prompt explicitly for edge cases, error states, and boundary conditions. "What would break this?" is a useful follow-up prompt.

### Documentation

```
/doc
```

Copilot Chat's `/doc` command generates docstrings from the current function. Useful for catching up documentation debt quickly.

Prompt pattern for richer docs:
> *"Document this function. Include: what it does, its parameters, return value, and at least one example."*

---

## Wrap-Up: What to Do Before Session 2

1. Confirm all team members have Copilot access via the org plan
2. Add a content exclusion file to your primary repository
3. Draft your team's minimal responsible use agreement (5 bullets maximum)
4. Each person: use Copilot for one real task before next session and note where it helped and where it didn't

---

## Discussion

- What's one thing you've accepted from Copilot without fully reading that you later had to change?
- What's the one team standard Copilot would most likely violate if it didn't know about it?
