# Session 2 — Prompts, Custom Instructions & Measuring What Matters

> Getting Copilot to work for your team — not just for the individual who happens to know the right prompt.

**Duration:** ~1 hour
**Objectives covered:**
- Write effective prompts for team-specific contexts
- Configure custom instructions so Copilot knows your standards by default
- Use Copilot in code reviews
- Measure and communicate Copilot's impact to stakeholders

---

## Opening Recap

Session 1 covered the foundation: what Copilot is, how to set it up for a team, and the principles of responsible use.

The problem those things don't solve: **Copilot still doesn't know who you are.**

It doesn't know you use EF Core. It doesn't know your components need aria-labels. It doesn't know services shouldn't call the database directly. It doesn't know you have a naming convention for DTOs.

Session 2 is about closing that gap — permanently.

---

## Part 1 — Writing Effective Prompts (20 min)

Prompting Copilot well is a skill. It's learnable, and it compounds when the whole team gets good at it.

### The Anatomy of a Good Prompt

A weak prompt: *"Write a service to handle orders."*

A strong prompt: *"Write a C# OrderService class in the Application layer. It should have a method PlaceOrderAsync that takes a PlaceOrderCommand, validates that the product exists using IProductRepository, creates an Order entity, persists it via IOrderRepository, and returns an OrderResult. Follow our layered architecture — no direct DB access in the service. Include XML doc comments."*

The difference is **specificity of intent + explicit constraints**.

### The Four Ingredients of a Strong Prompt

| Ingredient | What It Adds | Example |
|---|---|---|
| **Role/Context** | Tells Copilot what kind of code environment it's in | *"In a .NET 8 Web API using clean architecture..."* |
| **Precise Task** | What to build, not just what category it belongs to | *"...create a PlaceOrderAsync method..."* |
| **Explicit Constraints** | Your standards, patterns, and non-negotiables | *"...using IOrderRepository, no raw SQL, include auth check..."* |
| **Output Format** | What you want back and how | *"...return an OperationResult<OrderDto>, include XML docs"* |

> **Take:** Most developers use the first ingredient and skip the rest. That's why Copilot produces generic code that needs heavy editing. Investing 30 seconds in a complete prompt saves 5 minutes of cleanup — and produces code that actually passes review.

### Prompt Patterns for Common Tasks

**Generating a class:**
```
Create a [ClassName] in [namespace/layer]. It should [primary responsibility].
Dependencies: [list interfaces]. Constraints: [your standards].
Return type: [exact type]. Include: [tests / docs / error handling].
```

**Generating tests:**
```
Write xUnit tests for [MethodName]. Cover:
- Happy path: [describe]
- Edge case: [describe]
- Error case: [describe]
Use [Moq / specific test library]. Mock [list dependencies].
```

**Explaining code:**
```
Explain what this code does. Focus on: the intent, any side effects,
and any potential issues given that we use [your context, e.g., EF Core with async patterns].
```

**Reviewing a PR diff:**
```
Review this diff. Check for:
- Missing null checks
- Auth middleware presence on new endpoints
- Naming convention violations (our DTOs use the suffix 'Dto')
- Missing test coverage for new branches
```

### The Iteration Mindset

Copilot is a conversation, not a one-shot generator. The best results come from prompting, reviewing, then refining:

```
Round 1: Generate the basic structure
Round 2: "Add error handling for [specific case]"
Round 3: "Refactor the [part] to use [your pattern] instead"
Round 4: "Write tests for this"
```

> **Take:** Developers who get frustrated with Copilot are often treating it like a vending machine — one input, expected output. Teams that get the most value treat it like a junior pair-programming partner: you give direction, you check the work, you ask for revisions.

---

## Part 2 — Custom Instructions: Making Copilot Know Your Team (20 min)

Custom instructions are the single highest-leverage thing a team can do to improve Copilot consistency.

They are a persistent context file that Copilot loads before every interaction — so your standards are always in scope, without anyone having to type them into every prompt.

### What Custom Instructions Are

A `.github/copilot-instructions.md` file at the root of your repository.

Copilot reads this file and applies it as baseline context for all suggestions and chat interactions within that repo.

> **Take:** This is the team-level equivalent of Pillar 2 (Guardrails) from the AI-Augmented Development framework. The principle is identical: make your standards explicit and persistent so the tool operates within them by default.

### A Practical Custom Instructions Template

```markdown
# Copilot Custom Instructions — [Team/Project Name]

## Tech Stack
- Backend: .NET 8, C#, ASP.NET Core Web API
- Frontend: React 18, TypeScript, Tailwind CSS
- ORM: Entity Framework Core (no raw SQL)
- Testing: xUnit (backend), Vitest + Testing Library (frontend)
- Auth: JWT via our AuthMiddleware

## Architecture Rules
- Controllers only call Services. Services only call Repositories.
- No business logic in Controllers or Repositories.
- All async methods must use CancellationToken where applicable.
- Services return OperationResult<T>, not raw types or exceptions.

## Naming Conventions
- DTOs: suffix with 'Dto' (e.g., OrderDto, CreateOrderDto)
- Commands: suffix with 'Command' (e.g., PlaceOrderCommand)
- Repositories: prefix with 'I' interface (e.g., IOrderRepository)
- React components: PascalCase file names matching component name

## Code Standards
- No var in C# — use explicit types always
- No inline styles in React — use Tailwind classes
- All API endpoints must include [Authorize] or explicit [AllowAnonymous]
- All interactive React elements must have aria-label or aria-labelledby
- Minimum 80% test coverage on new code

## What NOT to generate
- Raw SQL queries
- Class components in React
- Console.log statements in production code
- Magic strings — use constants or enums
```

### Rolling Out Custom Instructions as a Team

1. **Draft collaboratively** — have the team identify the top 10 things Copilot consistently gets wrong. Those become the first instructions.
2. **Start small** — 15 focused rules are more effective than 50 vague ones.
3. **Treat it as a living document** — when Copilot produces something that doesn't fit your standards, the question is: "Should this be in the instructions file?"
4. **Version it** — it's in your repo. Review changes to it like any other architectural decision.

> **Take:** The custom instructions file is a forcing function for your team to articulate standards they've never written down. The process of writing it surfaces disagreements you didn't know existed — which is valuable regardless of Copilot.

### Repo-Level vs. Personal Instructions

Custom instructions can also be set per-user in VS Code settings for cross-repo preferences. Establish which standards belong where:

| Scope | Belongs In |
|---|---|
| Project-specific patterns, stack, naming | `.github/copilot-instructions.md` (repo-level) |
| Personal workflow preferences | VS Code user settings |
| Org-wide security policies | GitHub org-level Copilot policy settings |

---

## Part 3 — Copilot in Code Reviews (10 min)

Code review is one of the most underused Copilot use cases at the team level.

### What Copilot Can Do in a Review

**In VS Code (on a PR diff):**
- Summarise what changed and why
- Flag potential issues within the visible context
- Suggest improvements to specific blocks

**In GitHub (Copilot Enterprise):**
- Generate a PR summary automatically from the diff
- Answer questions about the PR in natural language
- Highlight files that might need closer attention

### Effective Review Prompts

Use Copilot Chat on a selected code block during review:

> *"Does this code handle the case where [edge case]?"*

> *"Is there anything in this diff that could cause issues with our auth middleware?"*

> *"This method is 80 lines. Suggest how it could be split without changing its behaviour."*

> *"Does this React component follow accessibility best practices?"*

### What Copilot Cannot Replace in a Review

- Understanding whether the feature solves the right problem
- Evaluating architectural trade-offs in context of the whole system
- Assessing whether a design is maintainable at scale
- The human judgment of "this feels wrong, let me think about why"

> **Take:** The temptation is to use Copilot to speed up reviews and reduce cognitive load. That's fine for the mechanical parts. But the most important questions in a code review — *"is this the right approach?"* — are precisely the ones Copilot is weakest at. Use it for the checklist, not the judgment.

---

## Part 4 — Measuring and Communicating Impact (10 min)

Copilot adoption without measurement is just a vibe. You need numbers to make decisions, sustain investment, and demonstrate value to stakeholders.

### The Metrics That Actually Matter

**Velocity Metrics** (from GitHub Copilot Metrics API):

| Metric | What It Measures |
|---|---|
| **Acceptance Rate** | % of suggestions accepted vs. shown. Healthy range: 25–35%. Lower = poor context. Higher = possible over-acceptance without review. |
| **Lines of Code Accepted** | Volume of AI-assisted code in the codebase. Rising trend = growing adoption. |
| **Active Users** | % of licensed users with at least one accepted suggestion. Low = adoption problem, not a Copilot problem. |

**Quality Metrics** (from your existing tooling):

| Metric | What It Measures |
|---|---|
| **PR review cycle time** | Is AI-assisted code taking more or less time to review? |
| **Post-merge defect rate** | Are AI-assisted PRs introducing more bugs? |
| **Test coverage trend** | Is coverage improving or degrading with AI assistance? |

> **Take:** The acceptance rate is the most commonly misread metric. A high acceptance rate isn't automatically good — it could mean developers are accepting suggestions without reading them. Pair it with defect rate to understand whether accepted suggestions are *correct*, not just *convenient*.

### The Metric Most Teams Miss: Rework Rate

Track how often Copilot-assisted code is modified significantly within the same sprint or the sprint after.

High rework rate = Copilot is generating code that looks right but requires heavy adjustment. This usually points to insufficient context or missing custom instructions — solvable problems.

### Communicating to Stakeholders

Stakeholders care about outcomes, not tool features. Frame Copilot's impact in terms they recognise:

| Avoid | Prefer |
|---|---|
| "Copilot is generating 40% of our code" | "Developer time spent on boilerplate has decreased by ~40%" |
| "Acceptance rate is 28%" | "We're seeing measurable reduction in time-to-PR for routine features" |
| "Copilot writes tests now" | "Test coverage has increased without a proportional increase in developer time" |

A simple monthly snapshot to share internally:
- **Adoption:** X of Y licensed developers actively using Copilot
- **Velocity:** Average PR time for Copilot-assisted features vs. baseline
- **Quality:** Defect rate comparison (AI-assisted vs. non-assisted PRs)
- **Trend:** One observation about where impact is strongest or weakest

---

## Closing: The Compounding Team Advantage

Individual Copilot usage gives you personal productivity. Team-level Copilot usage — with shared instructions, agreed prompt patterns, and a feedback loop — gives you something more valuable:

**A codebase that looks like it was written by one consistent, well-trained developer.**

That's what custom instructions, shared prompting standards, and measurement buy you. Not just speed. Consistency at scale.

> The teams that get the most from Copilot are the ones who spent time on the inputs — the context, the instructions, the standards — before they started measuring the outputs.

---

## Before You Leave: Action Items

1. Create `.github/copilot-instructions.md` in your primary repo — start with 10 rules from today's exercises
2. Identify 3 prompt patterns your team will standardise on for recurring tasks
3. Enable the Copilot Metrics API and set a reminder to review it monthly
4. Schedule a 30-minute retrospective in 4 weeks: *"What did Copilot get right? What does the instructions file need?"*

---

## Discussion

- What's one thing you'd put in your custom instructions file right now — the first rule that comes to mind?
- If you had to justify continued Copilot investment to your manager next month, what metric would you lead with, and why?
