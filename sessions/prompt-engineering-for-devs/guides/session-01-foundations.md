# Session 1 — Prompt Engineering Foundations

> A bad prompt doesn't fail loudly. It produces something plausible but wrong — and you might not notice until it's in production.

**Duration:** ~1 hour
**Objectives covered:**
- Understand why prompt quality determines output quality
- Learn the four core ingredients of an effective prompt
- Apply core prompting patterns to real development tasks
- Recognise and fix the most common prompting mistakes

---

## Opening: You're Already Doing It Wrong (Probably)

Show of hands — who has had one of these experiences:

- Asked the AI to write a function, got something generic that didn't fit your codebase
- Asked for a refactor, got back the same code with a comment added
- Asked it to "fix the bug," got a different bug
- Got a perfectly working solution for the wrong problem

These are not AI failures. They are prompt failures.

The model does exactly what you asked. The problem is almost always that what you asked and what you meant were not the same thing.

> **The core insight:** AI models are extremely literal and extremely capable. The gap between what you get and what you want is almost always a gap in how precisely you expressed what you want.

---

## Part 1 — Why Prompts Matter: The Context Window (10 min)

### What the Model Actually Sees

When you send a message to an AI model, it sees exactly one thing: the text in its context window. That's it.

It has no memory of your previous sessions (unless explicitly provided). It cannot see your codebase (unless you paste it or connect it via MCP). It does not know your team's standards (unless you tell it). It has no idea what "the usual way we do it" means.

Every inference starts fresh from the context provided.

> **Take:** Think of every prompt as a brief for a highly skilled contractor who has just walked in the door. They are excellent. They know nothing about your project. You have 30 seconds to explain the task. How precise are you?

### The Quality Gradient

The same task, three different prompts:

**Prompt A:** `Write a function to validate an email`

**Prompt B:** `Write a TypeScript function that validates an email address. Return true if valid, false if not.`

**Prompt C:**
```
Write a TypeScript function named validateEmail.

Input: email (string)
Output: boolean — true if valid, false if not

Rules:
- Use a regex that covers standard RFC 5322 format
- Must handle edge cases: empty string, missing @, missing TLD
- Do not use external libraries
- Include JSDoc comment with one usage example

Our existing validation functions follow this pattern: they are pure functions 
with no side effects, always return a primitive type.
```

All three get you *something*. Only C gets you something you'd actually use without modification.

The cost of C over A: about 20 extra seconds of typing.
The return: no back-and-forth, no editing, no "almost right."

---

## Part 2 — The Four Ingredients (20 min)

Every effective prompt has four ingredients. You don't always need all four — but every one you omit increases the chance of a misaligned response.

---

### Ingredient 1 — Role / Context

*Tell the model who it is and what situation it's operating in.*

Without context, the model defaults to a generic, helpful assistant. With context, it adopts the perspective, vocabulary, and priorities you need.

**Weak:** `Explain this code`

**Strong:** `You are a senior .NET developer reviewing a pull request. Explain what this C# method does, focusing on any potential performance or security issues a code reviewer should flag.`

The role instruction doesn't limit the model — it focuses it. The output is more relevant because the perspective is specific.

**Development contexts to use:**
- `You are a senior [language/framework] developer...`
- `You are a security-focused code reviewer...`
- `You are a developer onboarding to this codebase for the first time...`
- `You are a technical writer documenting this API for external developers...`

> **Take:** Role prompting is not about pretending the AI is something it's not. It's about activating the relevant subset of its knowledge. "Senior .NET developer reviewing a PR" produces different output from "helpful assistant" — because the task context is different, and the model knows what a senior .NET developer would care about.

---

### Ingredient 2 — Precise Task

*Define the task with specificity that leaves no room for interpretation.*

This is where most developers under-specify. "Write a service" is not a task. "Write a C# OrderService class in the Application layer with a PlaceOrderAsync method that takes a PlaceOrderCommand and returns an OperationResult<OrderDto>" is a task.

**The test:** Could a talented developer you've never met produce exactly what you want from this description alone? If not, add more specificity.

**Weak:** `Refactor this function`

**Strong:** `Refactor this function to: (1) extract the validation logic into a separate private method named validateInput, (2) replace the nested if/else with early returns, (3) preserve all existing behaviour — do not change what the function does, only how it's structured.`

Notice the strong version also defines what *not* to change — equally important for tasks involving existing code.

---

### Ingredient 3 — Explicit Constraints

*State your non-negotiables before the model starts generating.*

Constraints are the things that turn generic correct code into code that fits your context. Without them, the model uses its training data's defaults — which are not your team's defaults.

**Types of constraints to include:**

| Constraint Type | Example |
|---|---|
| Language / version | `TypeScript 5, strict mode` |
| Framework / library | `React 18 functional components only, no class components` |
| Architecture | `Service layer only — no direct DB access` |
| Standards | `No raw SQL — use Entity Framework Core` |
| Style | `Explicit types in C#, no var` |
| What to avoid | `No external libraries for this` |
| Testing | `Include xUnit tests with at least one edge case` |

> **Take:** Constraints feel like extra work. They are the opposite. Every constraint you omit is a decision the model makes on your behalf — usually defaulting to whatever was most common in its training data. That might not be wrong. But it's not deliberately yours.

---

### Ingredient 4 — Output Format

*Tell the model exactly what you want back and how.*

Unspecified output format produces whatever the model decides is appropriate. That might be a long explanation when you wanted just the code. Or code with no explanation when you needed to understand the reasoning. Or a function when you needed a class.

**Format directives:**

```
Return only the code, no explanation.
```
```
Return the code first, then a brief explanation of the key decisions.
```
```
Return as a numbered list of issues, each with: issue, severity (high/medium/low), suggested fix.
```
```
Return a JSON object with keys: function_name, parameters, return_type, description.
```

**Length directives:**
```
Keep the response under 30 lines.
Summarise in one paragraph.
Be exhaustive — I want every edge case covered.
```

> **Take:** Output format is often the last thing developers think about and the first thing that causes friction. Deciding what you want back before you send the prompt is also a forcing function — it makes you think clearly about what "done" looks like.

---

## Part 3 — Applying the Four Ingredients: Live Examples (20 min)

### Exercise 1: Code Generation

**Task:** Write a middleware function that logs request duration in an Express.js API.

**Before (weak prompt):**
```
Write Express middleware to log requests
```

**After (applying the four ingredients):**
```
Role: You are a senior Node.js developer writing production middleware.

Task: Write an Express.js middleware function named requestLogger.

Behaviour:
- Log the HTTP method, path, status code, and duration in milliseconds on each request
- Duration is measured from when the request enters the middleware to when the response is sent

Constraints:
- TypeScript
- Use console.log with a structured format: [METHOD] /path → statusCode (Xms)
- Do not use any external logging libraries
- Handle cases where res.statusCode may not be set (default to 0)

Output: The middleware function only — no Express app boilerplate, no imports other
than what the function itself needs.
```

Try both in your AI tool. Compare the outputs.

---

### Exercise 2: Code Review

**Task:** Review a function for issues.

**Before:**
```
Review this function
[paste code]
```

**After:**
```
You are a senior developer doing a thorough code review. Review this function for:
1. Correctness — does it do what it appears to intend?
2. Edge cases — what inputs could cause unexpected behaviour?
3. Security — any injection risks, unsafe operations, or trust issues?
4. Performance — any obvious inefficiencies?
5. Readability — is anything unnecessarily complex or unclear?

For each issue found, provide:
- Category (from the list above)
- Severity: high / medium / low
- The specific line or pattern
- A suggested fix or improvement

[paste code]
```

---

### Exercise 3: Debugging

**Task:** Help fix a failing test.

**Before:**
```
This test is failing, why?
[paste test and error]
```

**After:**
```
Context: .NET 8, xUnit, using Moq for mocking. This is an integration test for
our OrderService.PlaceOrderAsync method.

The following test is failing with this error: [paste error]

Test code: [paste test]
Production code: [paste method under test]

Task: Identify the root cause of the failure. Do not suggest rewriting the test — 
explain what the existing test is asserting and why it's failing given the 
current implementation. Then suggest the minimal change to fix the issue.
```

---

## Part 4 — The Most Common Prompting Mistakes (10 min)

### Mistake 1: Asking for One Thing When You Need Three

"Fix this function" — do you want it to fix the bug, improve performance, and add error handling? Or just fix the bug?

**Fix:** One prompt, one primary objective. If you need multiple things, do them in sequence.

### Mistake 2: Providing Code Without Explaining Intent

```
Refactor this:
[100 lines of code]
```

The model doesn't know what it's for, what it should do, or what good looks like.

**Fix:** Always explain the purpose of the code before asking for changes to it.

### Mistake 3: Asking Questions Instead of Giving Tasks

"Can you write a function that validates emails?" versus "Write a function that validates emails."

Questions invite the model to negotiate. Instructions produce output.

**Fix:** Use imperative language. State the task directly.

### Mistake 4: Accepting the First Response Without Iteration

The first response is rarely the final answer. It's the starting point for a conversation.

**Fix:** Treat each response as a draft. Follow up with refinements: "That's good, but replace the regex with a simpler version" or "Add error handling for null inputs."

### Mistake 5: Ignoring What You Can't Explain

If the model produces code you can't explain, do not ship it. Ask the model to explain it first:

```
Explain what this function does line by line. Focus on any non-obvious parts.
```

> **Take:** This isn't just a quality control step — it's a learning step. If you regularly ask the model to explain what it generated, you build understanding rather than dependency.

---

## Wrap-Up: The Prompting Habit

The four ingredients aren't a template to fill out mechanically. They're a checklist to run mentally before every non-trivial prompt:

- **Role:** Have I told it who it is and what situation it's in?
- **Task:** Is my task description specific enough that no interpretation is required?
- **Constraints:** Have I stated my non-negotiables?
- **Format:** Do I know what I want back?

The first few times you do this deliberately, it feels slow. After a week, it becomes automatic — and your AI interactions become measurably more useful.

---

## Before Session 2

Pick one real task from your current work. Write the prompt twice: once the way you'd normally write it, once applying all four ingredients. Compare the outputs.

Bring both prompts and both outputs to Session 2.

---

## Discussion

- What's the most frustrating recurring AI response you get — and which ingredient was missing from the prompt that produced it?
- What's one constraint your team has that you've never explicitly put in a prompt?
