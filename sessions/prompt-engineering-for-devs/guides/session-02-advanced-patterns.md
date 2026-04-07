# Session 2 — Advanced Prompting Patterns

> Once you know the basics, the difference between good and great is knowing which technique to reach for — and why.

**Duration:** ~1 hour
**Objectives covered:**
- Apply chain-of-thought prompting to complex reasoning tasks
- Use few-shot prompting to enforce patterns and style
- Design system prompts for persistent team context
- Build prompts for agentic, multi-step workflows
- Create and maintain a team prompt library

---

## Opening: Beyond the Single-Shot Prompt

Session 1 covered the anatomy of a good prompt. That gets you most of the way there for straightforward tasks: generate this function, review this code, explain this concept.

But some tasks are not straightforward. They require the model to reason through multiple steps. They require stylistic consistency across many outputs. They involve agents that take actions, not just generate text.

The techniques in this session are specifically for those situations — and for building prompting into a team practice, not just an individual skill.

---

## Part 1 — Chain-of-Thought: Making the Model Show Its Work (15 min)

### What It Is

Chain-of-thought (CoT) prompting instructs the model to reason through a problem step by step before arriving at an answer.

Without it, the model jumps directly to a conclusion — and on complex tasks, that conclusion is often wrong because the model didn't reason through the intermediate steps.

With it, the model externalises its reasoning, which makes each step visible and correctable.

### Why It Works for Developers

Code is logic. Logic has steps. When you ask the model to skip the steps, it skips the reasoning — and produces code that looks right but has subtle logical errors.

**Without chain-of-thought:**
```
Does this recursive function handle all edge cases?
[paste function]
```

Result: "Yes, it handles the base case and the recursive case." (Often wrong.)

**With chain-of-thought:**
```
Analyse this recursive function for edge cases. 
Think through it step by step:
1. What is the base case? Is it correctly defined?
2. What happens on the recursive call — does the input always move toward the base case?
3. What happens with: empty input, single element, very large input, negative values?
4. Is there a risk of stack overflow?
5. After working through each of these, give your overall assessment.

[paste function]
```

Result: A structured analysis that surfaces issues the single-shot version missed — because the model had to reason through each scenario explicitly.

### The Key Phrase

The simplest chain-of-thought trigger: **"Think through this step by step."**

Research (Kojima et al., 2022) showed that adding this phrase alone significantly improves reasoning accuracy on complex tasks. It works because it signals to the model that you want the reasoning, not just the conclusion.

**Practical variations:**
```
Think through this step by step before writing any code.
```
```
Before answering, reason through the edge cases first.
```
```
Walk me through your reasoning as you analyse this.
```

### When to Use Chain-of-Thought

| Use it for | Skip it for |
|---|---|
| Debugging complex logic | Simple code generation |
| Architecture decisions | Routine refactoring |
| Security analysis | Formatting/style fixes |
| Performance trade-off analysis | Documentation |
| Reviewing code for subtle issues | Boilerplate tasks |

> **Take:** CoT adds tokens and time. It's not always worth it. The heuristic: if the task requires judgment and the consequences of a wrong answer are non-trivial, use CoT. If the task is mechanical and easily verifiable, skip it.

### Exercise: Debugging With Chain-of-Thought

Take a non-obvious bug from your codebase (or use a provided example). Compare these two prompts:

**Prompt A:** `Why is this function returning the wrong result? [paste code]`

**Prompt B:**
```
Debug this function. Think through it step by step:
1. What is this function supposed to do?
2. Trace through the execution with this input: [specific failing input]
3. At which step does the actual behaviour diverge from the expected behaviour?
4. What is the root cause?
5. What is the minimal fix?

[paste code]
```

Note how the structured reasoning in B surfaces the exact divergence point — rather than a guess.

---

## Part 2 — Few-Shot Prompting: Teaching by Example (15 min)

### What It Is

Few-shot prompting provides the model with 2–5 examples of the pattern you want before giving it the actual task. Instead of describing the output format in words, you show it.

This is particularly powerful for:
- Enforcing a specific code style or structure the model wouldn't default to
- Generating output in a proprietary format
- Maintaining consistency across many similar outputs (test cases, migration scripts, DTOs)

### The Pattern

```
[Example 1 input]
[Example 1 output]

[Example 2 input]
[Example 2 output]

[Example 3 input]
[Example 3 output]

Now do the same for:
[Your actual input]
```

### Development Example: Generating Test Cases

Your team writes tests in a specific structure that differs from the model's defaults:

```
Here are examples of how our team writes xUnit test methods:

---
// Input: testing happy path of a simple method
[Fact]
[Trait("Category", "Unit")]
public async Task PlaceOrder_WithValidCommand_ReturnsSuccessResult()
{
    // Arrange
    var command = OrderCommandBuilder.Valid().Build();
    _mockRepo.Setup(r => r.SaveAsync(It.IsAny<Order>())).ReturnsAsync(true);

    // Act
    var result = await _sut.PlaceOrderAsync(command);

    // Assert
    result.IsSuccess.Should().BeTrue();
    result.Value.Should().NotBeNull();
}

---
// Input: testing a validation failure
[Fact]
[Trait("Category", "Unit")]
public async Task PlaceOrder_WithMissingProductId_ReturnsValidationError()
{
    // Arrange
    var command = OrderCommandBuilder.Valid().WithProductId(Guid.Empty).Build();

    // Act
    var result = await _sut.PlaceOrderAsync(command);

    // Assert
    result.IsFailure.Should().BeTrue();
    result.Error.Should().Be(OrderErrors.InvalidProductId);
}

---
Now generate 3 test methods for CancelOrderAsync using the same structure.
The method should validate that: (1) a valid order can be cancelled, 
(2) a cancelled order cannot be cancelled again, (3) a non-existent order returns NotFound.
```

The model follows the exact structure — the `[Trait]` attribute, the builder pattern, the FluentAssertions style, the naming convention — because you showed it rather than described it.

> **Take:** Few-shot prompting is the closest thing to "training the model on your codebase" without actually fine-tuning it. Three well-chosen examples communicate more precisely than three paragraphs of instruction. If you have a pattern you enforce in code review, show it — don't describe it.

### When Few-Shot Outperforms Instructions

Use few-shot when:
- The output format is complex or proprietary
- You've tried describing the format in words and the model still gets it wrong
- You're generating many similar outputs (test cases, migrations, API endpoints) and need consistency
- The pattern involves subtle stylistic choices that are hard to articulate precisely

### Exercise: Migration Script Generation

Your team has a specific format for database migration scripts. Write 2 examples of a migration in your format, then ask the model to generate the next one from a schema description. Compare to asking without examples.

---

## Part 3 — System Prompts and Persistent Context (10 min)

### The Problem With Repeating Yourself

Every time you start a new AI session, you start from scratch. The model doesn't know your tech stack, your coding standards, or your architectural rules. You either repeat that context every time — which is tedious and inconsistent — or you skip it — which produces generic output.

System prompts (and their equivalents: custom instructions, CLAUDE.md files, Copilot instructions) solve this by providing persistent context that loads before every interaction.

### The Anatomy of a Good System Prompt

A system prompt for a development context should answer:

1. **Who am I working with?** (the model's operating context)
2. **What are we building?** (tech stack, architecture, purpose)
3. **What are the non-negotiables?** (standards, rules, patterns)
4. **What should output look like?** (format defaults)

**Template:**
```markdown
# Development Context

## Stack
- Backend: [language, framework, version]
- Frontend: [library, version]
- Database: [DB + ORM]
- Testing: [framework]
- Auth: [approach]

## Architecture Rules
- [Layer boundaries and who calls whom]
- [Data access rules]
- [Error handling pattern]

## Coding Standards
- [Language-specific style rules]
- [Naming conventions]
- [What to avoid]

## Default Output Format
- Return code first, then a brief explanation of key decisions
- Include relevant tests unless I say otherwise
- Flag any assumptions you made
```

### Where to Put It

| Tool | Where |
|---|---|
| GitHub Copilot | `.github/copilot-instructions.md` |
| Claude Code | `CLAUDE.md` in the repo root |
| ChatGPT | Custom Instructions (settings) |
| Claude.ai | Project instructions |
| VS Code (MCP context) | `.vscode/mcp.json` system fields |

> **Take:** The system prompt is the highest-leverage prompt you'll ever write. One well-crafted system prompt improves every interaction that follows, for every team member who works in that repo. Treat it like production code: review it, version it, improve it over time.

---

## Part 4 — Prompting for Agentic Workflows (10 min)

### What Changes With Agents

When you prompt a chat model, it responds. When you prompt an agent, it acts — reading files, writing code, running commands, calling APIs. The stakes are different.

A vague prompt in chat gets you a vague answer. A vague prompt in an agentic context gets you a sequence of actions you didn't intend, potentially modifying files you didn't expect.

**Agentic prompting requires more precision, not less.**

### The Agent Prompt Structure

```
Objective: [What the end state should look like]
Scope: [What the agent is and isn't allowed to touch]
Constraints: [Rules that apply to every action taken]
Verification: [How to confirm each step was successful before proceeding]
Stop conditions: [When to pause and ask, rather than continue]
```

**Example — asking an agent to implement a feature:**
```
Objective: Implement the CreateProduct endpoint as defined in the Gherkin spec 
at docs/specs/create-product.feature.

Scope:
- You may create and modify files in: src/Api, src/Application, src/Domain
- Do not modify: existing tests, database migrations, Program.cs
- Do not install new packages without asking first

Constraints:
- Follow all rules in CLAUDE.md
- No raw SQL — use the ProductRepository
- All new code must have corresponding unit tests
- Every API endpoint must include [Authorize]

Verification: After each file is created or modified, confirm it compiles 
before moving to the next file.

Stop condition: If you encounter a decision that requires architectural 
judgment (e.g., whether to create a new domain entity), stop and ask.
```

> **Take:** The stop condition is the most important part of an agentic prompt that most developers skip. Without it, the agent makes architectural decisions silently. With it, the agent pauses at the moments where human judgment actually matters — and proceeds autonomously through everything else.

### Scoping Agent Actions

Agents can do damage. Explicit scope limits are not paranoia — they are professional practice:

```
Only modify files in src/components/. 
Do not touch any test files.
Do not modify package.json.
If you need to create a new file, list it and ask for approval first.
```

The more autonomous the agent, the more explicit the scope constraints need to be.

---

## Part 5 — Building a Team Prompt Library (10 min)

### Why Individual Prompts Are Not Enough

If only one developer on your team knows the right prompt for generating a test in your format, the team's prompting quality is inconsistent. When they leave, that knowledge leaves.

A shared prompt library — a versioned collection of effective, tested prompts — compounds the team's prompting capability over time.

### What Goes in a Prompt Library

```
prompts/
  code-generation/
    new-service.md          # Prompt for generating a new application service
    new-api-endpoint.md     # Prompt for generating a .NET API controller + endpoint
    react-component.md      # Prompt for generating a React component from a spec
  code-review/
    security-review.md      # Prompt for security-focused code review
    performance-review.md   # Prompt for performance analysis
    accessibility-check.md  # Prompt for A11y review of React components
  testing/
    unit-test-generation.md # Prompt for generating xUnit tests in our format
    e2e-test-generation.md  # Prompt for generating Playwright tests from Gherkin
  debugging/
    root-cause-analysis.md  # Chain-of-thought debugging prompt
    test-failure-analysis.md
```

### The Prompt File Format

Each prompt file should contain:

```markdown
# [Task Name]

## When to use
[One sentence: the situation this prompt addresses]

## The Prompt
[The actual prompt — ready to copy-paste, with [PLACEHOLDERS] for variable parts]

## Variables
- [PLACEHOLDER]: description of what to put here
- [PLACEHOLDER]: description

## Example output
[Optional: an example of good output this prompt produces]

## Notes
[Any caveats, when this prompt works best, known limitations]
```

### Making the Library a Living Practice

The prompt library only stays useful if it's maintained:

1. **When a prompt produces a great result** — add it to the library
2. **When you edit a prompt to fix a problem** — update the library
3. **In sprint retrospectives** — ask: did any AI interactions frustrate us? Is there a prompt we're missing?
4. **When team standards change** — update the system prompt and relevant task prompts

> **Take:** The prompt library is the prompting equivalent of the guardrails file from the AI-Augmented Development framework. It encodes the team's collective prompting knowledge — so it compounds over time instead of living in individuals' heads.

---

## Bringing It All Together

The techniques from both sessions form a decision tree:

```
Is the task simple and mechanical?
  → Four ingredients, single-shot prompt

Does the task require reasoning through multiple steps?
  → Add chain-of-thought

Does the task need to match a specific format or style?
  → Add few-shot examples

Will I repeat this prompt or share it with the team?
  → Add to the prompt library

Is this for an agent taking real actions?
  → Add scope, constraints, verification, and stop conditions
```

### The Compounding Effect

An individual who improves their prompting saves minutes per day.

A team that builds a shared prompt library, maintains a system prompt, and treats prompting as a craft saves hours per week — with the savings compounding as the library grows and the system prompt matures.

The ceiling of AI tool value in your organisation is not the model's capability. It's the quality of the prompts that unlock it.

---

## Final Exercise: Build Your Team's First Three Prompts

As a group:

1. Identify the three most common AI tasks in your current project
2. For each one, write a prompt applying the four ingredients from Session 1
3. Decide: does any of them benefit from chain-of-thought or few-shot examples?
4. Format them as prompt library entries
5. Commit them to a `prompts/` directory in your repo

That's the start of your team's prompt library. Add to it every sprint.

---

## Discussion

- Which of today's techniques would have the most immediate impact on how your team currently uses AI?
- What's one task your team repeats often where a standardised prompt would prevent inconsistency?
- Who owns the prompt library — and how do you prevent it from going stale?
