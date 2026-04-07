# Session 2 — Real-World Use Cases: Solving Common Design-to-Code Problems

> The setup is done. Now let's use it to solve the problems that actually cost your team time.

**Duration:** ~1 hour
**Objectives covered:**
- Apply Figma and Pencil MCP to common design-to-code scenarios
- Understand how the session 1 skills map to real team workflows
- Build a repeatable pattern for each use case

---

## Opening: The Problems We Actually Have

Session 1 was about capability. Session 2 is about application.

Every developer on a product team encounters the same recurring problems at the design/code boundary:

1. Implementing a new component from a design spec
2. Keeping code in sync when a design changes
3. Ensuring Design System consistency across multiple developers
4. Debugging visual discrepancies between design and implementation
5. Onboarding to an unfamiliar design system quickly

These aren't occasional problems. They are the texture of daily work. The question is: does MCP meaningfully reduce the friction around them?

The answer is yes — and this session shows you exactly how.

---

## Use Case 1 — Implementing a New Component From a Figma Spec (15 min)

### The Old Way

Designer delivers a new `<PricingCard>` component in Figma. You:
1. Open Figma in the browser
2. Click through every layer to read the values
3. Write the component in VS Code
4. Go back to Figma to check the values you missed
5. Adjust, go back, adjust again

Average time to first working implementation: **25–45 minutes**, depending on complexity.

### The MCP Way

**Step 1:** Designer shares the Figma URL for the `<PricingCard>` component.

**Step 2:** In VS Code chat:
```
Read this Figma component: [URL]

Generate a React functional component in TypeScript named PricingCard.
Props: title (string), price (number), features (string[]), isPopular (boolean).
Use Tailwind CSS. Map all colour values to our design token names (use get_variable_defs 
to read the available tokens first). Include a highlighted variant for isPopular=true.
```

**Step 3:** The agent:
- Reads the Figma node structure
- Reads the file's variable definitions (design tokens)
- Generates the component with correct spacing, typography, and colour tokens
- Adds the `isPopular` variant based on the design's highlighted state

**Step 4:** You review, make minor adjustments, done.

Average time to first working implementation: **5–10 minutes**.

> **Take:** The 20–35 minute reduction isn't magic — it's context. The agent had access to the exact values from the design. You didn't have to be the translation layer between Figma and your editor. That's the MCP value proposition in one use case.

### When to Use `get_design_context` vs `get_screenshot`

- Use **`get_design_context`** when you need to generate code — it returns structured data (layout, spacing, tokens, component names)
- Use **`get_screenshot`** when you need a visual reference or are debugging a visual discrepancy — it returns a rendered image

Both can be used in the same session. Start with design context for generation, use screenshot for validation.

---

## Use Case 2 — Detecting and Updating Code When a Design Changes (10 min)

### The Problem

Designer updates the `<PricingCard>` — border-radius changed from `8px` to `12px`, and the highlighted variant now uses a different background token.

Without MCP: you find out in a design review, two sprints later, when someone screenshots the discrepancy.

### The MCP Way

At the start of any development session, ask the agent to compare the current design to the current implementation:

```
Read the current Figma design for PricingCard: [URL]
Read the current implementation in src/components/PricingCard.tsx
Identify any discrepancies between the design values and the code.
List them clearly with the design value vs the code value.
```

The agent reads both sources simultaneously and produces a diff:

```
Discrepancies found:
- border-radius: design = 12px (rounded-xl), code = 8px (rounded-lg)
- highlighted background: design = token 'brand-surface-accent', code = hardcoded '#0f766e'

Suggested fixes: [...]
```

You apply the fixes. The implementation is back in sync.

> **Take:** This use case is particularly powerful for teams that have a regular design review cadence. Before each sprint, run a "design sync check" across your key components. It takes minutes and prevents the drift that accumulates into expensive design debt.

---

## Use Case 3 — Enforcing Design System Consistency Across the Team (10 min)

### The Problem

Your team has a design system. It lives in Figma. It has tokens for colour, spacing, and typography. But different developers implement the same visual properties differently — one uses `text-teal-600`, another uses `#0d9488`, another uses `var(--color-brand)`. All three are the same colour. None of them are the design token name.

Over time, the codebase has dozens of colour values that should be one token. When the design system updates the brand colour, you have to find and fix all of them.

### The MCP Way

**Before generating any component:**

```
Read the design variables from this Figma file: [URL]
Create a mapping of: raw colour values → token names.
I will use this in all subsequent code generation.
When generating components, always use token names, never raw hex values.
```

The agent reads all variable definitions and holds the mapping in context. Every subsequent code generation in that session uses token names automatically.

**For existing code:**

```
Read the colour variables from this Figma file: [URL]
Scan src/components/ for any raw hex colour values that match a design token.
List each file, the current value, and the token name it should use.
```

The agent produces an audit. You work through it systematically, replacing raw values with tokens. The codebase becomes design-system-compliant.

> **Take:** This is one of those use cases that doesn't sound exciting but has enormous long-term impact. A codebase that consistently uses token names instead of raw values is a codebase where a design system update takes minutes, not days. MCP makes the audit fast enough that it actually gets done.

---

## Use Case 4 — Generating a Pencil Design From a Written Spec (10 min)

### The Problem (Reversed Direction)

Not all design work starts with a designer. Sometimes a developer needs to prototype a UI quickly — for a proof of concept, a technical demo, or a feature that doesn't yet have design resources.

Pencil's MCP enables write operations on the canvas, which means the AI agent can generate a design, not just read one.

### The MCP Way

With Pencil open in VS Code:

```
Using the Pencil MCP, create a layout for a user profile card.
It should contain:
- A circular avatar placeholder (64x64)
- A name (heading, large)
- A role/title (subheading, muted)
- Two action buttons: "Message" (primary) and "Follow" (secondary)
Use the spacing and typography guidelines from the active Pencil file's design variables.
```

The agent uses `batch_design` operations to insert nodes, set their properties, and apply the design variables — producing a structured layout directly on the canvas.

> **Take:** This is the use case that feels most like the future. Design and code being authored in the same environment, by the same AI, with the same context. It won't replace a professional designer — but it reduces the design debt that accumulates when development moves faster than design capacity.

### What the Agent Uses Under the Hood

- `get_editor_state` — to understand the current canvas and active file
- `get_guidelines` — to load design system rules and component usage patterns
- `get_variables` — to read token values before applying them
- `batch_design` — to execute insert, update, and position operations on the canvas
- `get_screenshot` — to verify the result visually

---

## Use Case 5 — Onboarding to an Unfamiliar Design System (10 min)

### The Problem

You join a new project. There's a Figma design system with 200+ components and a Pencil file with established patterns. Understanding it well enough to implement new features consistently takes days — and you still get it wrong in the first few PRs.

### The MCP Way

**Day 1 onboarding prompt:**

```
Read the design system Figma file: [URL]
Give me a structured summary of:
1. The colour tokens available and their intended usage
2. The typography scale (what tokens exist for headings, body, captions)
3. The spacing scale
4. The 5 most commonly used base components and their props/variants
5. Any layout patterns defined (grid, card, section)
```

The agent reads the actual design system — components, variables, styles — and produces a structured reference document. In 2 minutes, you have context that would have taken 2 days of Figma exploration to accumulate.

**For component-specific questions:**

```
I'm implementing a new form. Which Figma components should I use for:
- Text inputs
- Select dropdowns
- Validation error messages
- Submit buttons

Read the relevant components: [file URL] and give me their variants and usage rules.
```

The agent reads the components, returns their variants, their intended usage context, and any documented rules — so your implementation starts from the right components, not from scratch.

> **Take:** Onboarding is the highest-leverage use case for MCP adoption across teams. The time-to-productive for a new developer on a design-system-heavy project drops significantly when the AI can answer "what component should I use here?" from the live design system rather than from memory or guess.

---

## Use Case 6 — Visual Debugging: "Why Doesn't This Look Right?" (5 min)

### The Problem

Your component renders. It doesn't look like the design. Something is off, but you can't tell if it's padding, line-height, font-weight, or a colour token mismatch.

### The MCP Way

```
Take a screenshot of this Figma component: [URL]
Now look at this screenshot of my implementation: [paste or describe]
What are the visual differences? Focus on spacing, typography, and colour.
```

Or, for a more precise diff:

```
Read the design context for this Figma node: [URL]
Compare it against this CSS/Tailwind code: [paste current implementation]
What values in the code don't match the design spec?
```

The agent compares structured design data against code values and identifies the discrepancies precisely — no eyeballing, no trial and error.

---

## Bringing It Together: The Daily MCP Workflow

These six use cases aren't isolated tools. They form a natural daily workflow:

```
Morning
  └─ Design sync check: any changes in Figma since yesterday?
      → Use Case 2 (detect design drift)

Feature work
  └─ New component to implement
      → Use Case 1 (component from Figma spec)
  └─ No designer available, need to prototype
      → Use Case 4 (generate in Pencil)

Quality
  └─ PR review: are we using correct tokens?
      → Use Case 3 (design system consistency audit)
  └─ "Why does this look off?"
      → Use Case 6 (visual debugging)

Onboarding / unfamiliar areas
  └─ "What components should I use here?"
      → Use Case 5 (design system exploration)
```

---

## The Bigger Picture: What This Changes for Teams

Individual MCP usage saves minutes per task. At team scale, it changes something more fundamental:

**Design and code become a single conversation.**

When every developer can read the live design system, generate implementation-accurate code, and detect drift automatically — the gap between "design complete" and "code correct" compresses dramatically.

Code reviews stop being about "this doesn't match the design." They become about architecture, logic, and edge cases — the decisions that actually require human judgment.

> The handoff ritual doesn't disappear. But it stops being a source of friction, rework, and lost context. MCP makes the design the source of truth — not a reference you visit once and then approximate from memory.

---

## Discussion

- Which of these six use cases would have the highest immediate impact for your current project?
- What's one recurring design-to-code problem you have that we didn't cover — and how might MCP address it?
- If design and code were always in sync automatically, what would your team spend the saved time on?
