# Session 6 — Pillar 3: The Agent's Compliant Execution Pipeline

> *The Execution Layer* — This is where speed happens. But speed without compliance is just fast failure.

---

## Setting the Stage

We now have:
- **R1** — Precise contracts that define exactly what to build
- **R2** — Non-negotiable guardrails that define exactly how to build it

Pillar 3 is where the Agent actually does the work.

The question is: how do we ensure that what comes out the other side is correct, compliant, and ready for human review — without slowing down the loop?

---

## The Governing Principle: Compliance Over Creativity

This is the most important statement in the entire framework:

> **The Agent's primary directive is to achieve 100% compliance with R1 and R2. Creative shortcuts are explicitly forbidden.**

This sounds restrictive. It is. Intentionally.

The Agent's job is not to be clever. It is not to find a better architecture. It is not to suggest a more elegant pattern. Its job is to **implement what was specified, the way it was specified**.

Creativity is a human responsibility. Execution is the Agent's.

> **Take:** This is actually liberating once you internalize it. You don't have to worry that the Agent will go off-script. You don't have to wonder what it decided. The system is deterministic by design.

---

## The Three-Step Execution Loop

The Agent follows this rigid internal loop for every feature, without exception:

### Step 1 — Read & Interpret R1

The Agent ingests the full Gherkin specification and JSON Schemas.

It extracts:
- The precise behavior expected for each scenario
- The exact data structures for request/response payloads
- The component state shape
- The error conditions and their expected responses

It does not begin planning until it can answer: *"What does success look like, exactly?"*

---

### Step 2 — Plan Against R2

The Agent generates a detailed execution plan before writing a single line of code.

For each task in the plan, it cross-references against R2:

```
Task: Create POST /api/calculate/add endpoint
  ✓ Must include [Authorize] attribute (R2: Security)
  ✓ Must use ICalculatorRepository, not raw DB calls (R2: Data Access)
  ✓ Must generate unit test with 80% coverage (R2: Testing)
  ✓ Controller only calls Service (R2: Architecture)
```

The plan is essentially an R2 compliance checklist applied to R1 requirements. Only when the plan is complete does implementation begin.

---

### Step 3 — Code, Test & Validate

The Agent executes the plan in this sequence:

1. **Clarify before coding** — Asks any remaining questions that would prevent correct implementation (not questions about architecture — those are answered by R1 and R2)
2. **Write .NET and React code** — Implementing the feature according to the plan
3. **Generate tests concurrently** — Unit tests and integration tests written alongside the code, not after
4. **Self-Correction** — Runs all tests and internally checks the generated code against R2 rules using linter-like constraints

---

## The Self-Correction Mechanism

This is what separates the Compliant Execution Pipeline from simply "using Copilot."

After generating code, the Agent runs an internal compliance check:

```
Generated code review:
  ✓ ORM used for all DB queries
  ✓ Auth middleware present
  ✓ No raw SQL detected
  ✗ Variable declared with 'var' instead of explicit type (C#)
  → Auto-correcting...
  ✓ Type now explicit: 'CalculationResult result = ...'

  ✓ React component uses functional syntax
  ✗ Inline style detected: style={{ fontSize: '20px' }}
  → Auto-correcting to Tailwind class: className="text-xl"
  ✓ Corrected

Compliance check: PASSED
```

> **Take:** This is the key architectural innovation. The Agent doesn't just write code — it audits its own output against your standards before submitting. By the time a human sees the PR, boilerplate compliance has already been enforced.

---

## The Critical Compliance Rule

> **If generated code is functionally complete (passes R1 acceptance tests) but violates an R2 guardrail, it is flagged as a failure.**

The code will not be submitted for human review until it is auto-corrected.

This means:

- A feature that works correctly but uses raw SQL → **failure, auto-corrected**
- A React component that renders correctly but has no aria-label → **failure, auto-corrected**
- An API endpoint that returns the right data but has no auth middleware → **failure, auto-corrected**

The human reviewer receives code that has already passed both the functional test suite and the standards compliance check. Their attention can go to architecture, intent, and business logic.

---

## What the Human Reviewer Sees

Before this pipeline, a code review might include:

- Fixing missing auth middleware
- Correcting a raw SQL query
- Adding aria-labels to interactive elements
- Pointing out that a service is calling the DB directly

After this pipeline, those issues don't reach the reviewer. What remains:

- Does the implementation reflect the right business logic?
- Are there edge cases the contract didn't capture?
- Does the architecture make sense for where the system is going?

> **Take:** This is what "code review as a learning opportunity" looks like in practice. When the mechanical compliance is automated, the human conversation becomes about decisions — not mistakes.

---

## What This Pipeline Is Not

- It is **not** an autopilot. The Agent follows the loop; humans define the inputs.
- It is **not** infallible. The Agent can still make logical errors. That's what R4 (the feedback loop) is for.
- It is **not** a replacement for thinking. The contracts and guardrails require deep expertise to write well.

---

## Take-Away From This Session

The execution layer is fast because R1 and R2 remove all the decision-making from it.

The Agent doesn't need to think about architecture — that's in R2.
The Agent doesn't need to think about what to build — that's in R1.
The Agent just needs to execute, check compliance, and correct.

> **Speed comes from removing ambiguity upstream, not from moving faster downstream.**

---

## Discussion

- What percentage of your current code review comments are about style, standards, or patterns — things that could theoretically be automated?
- If you could guarantee every PR that arrived for review was already standards-compliant, how would that change your review process?
