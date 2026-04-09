# Session 2 — Common Use Cases: Where Serena MCP Solves Real Problems

> Setup is the easy part. The value is in knowing when to reach for it.

**Duration:** ~1 hour
**Objectives covered:**
- Apply Serena's symbolic tools to recurring large-codebase challenges
- Understand where Serena outperforms generic file-based AI tooling
- Build a repeatable prompt pattern for each use case

---

## Opening: When File-Based AI Tooling Fails

Session 1 was about capability. Session 2 is about application.

The honest question is: *when does Serena actually matter?* The answer is not every task. For a small self-contained feature in a 10-file project, the AI agent's built-in file tools are fine. Serena's value is proportional to codebase size and complexity.

The use cases in this session share a common pattern: they are tasks where the AI agent, using only file reading and text search, either fails outright, produces incorrect output, or consumes so many tokens that the session becomes impractical.

Serena makes each of these tasks reliable.

---

## Use Case 1 — Safe Renaming Across a Large Codebase (10 min)

### The Problem

You have a method called `getUserData`. It is implemented in a service, called in three controllers, referenced in two interfaces, mocked in four test files, and documented in a type definition file. You need to rename it to `fetchUserProfile` because the team's new naming conventions distinguish "get" (synchronous cache reads) from "fetch" (async network calls).

Without Serena, you ask the agent to rename it. It does a string search for `getUserData`, finds 12 occurrences, renames them. Two days later, a test fails in CI — a mock it didn't find because the method was referenced via an interface alias.

### The Serena Way

```
Using Serena, find all references to the getUserData symbol in this project.
Then rename it to fetchUserProfile everywhere it is referenced — including 
indirect references through interfaces and type aliases.
Show me the complete list of files that will be changed before making any edits.
```

The agent uses Serena's reference search to build the complete reference graph — not a string search, but a symbol-aware lookup. It presents the full list of affected files. You review it, confirm, and the agent proceeds.

Every call site is updated. The refactor is complete.

> **Take:** The rename itself took seconds. The confidence took minutes — because you saw the complete impact before it happened. That combination (full visibility + precise execution) is what makes Serena valuable for refactoring in mature codebases.

### What Serena Uses Under the Hood

- `find_symbol` — locate the canonical definition of `getUserData`
- `find_referencing_symbols` — enumerate every call site, including indirect ones
- `replace_symbol_body` / LSP rename — execute the rename at the symbol level

---

## Use Case 2 — Implementing a Feature That Touches Multiple Files (15 min)

### The Problem

You are asked to add audit logging to all write operations in the API layer. The API layer has 14 controllers. Each controller has between 2 and 8 write methods (POST, PUT, DELETE). The audit log should capture the authenticated user, the timestamp, the operation name, and the affected entity ID.

Without Serena, the agent reads files one by one, loses context between them, and produces inconsistent implementations — different method naming, different payload structures, missing fields in some controllers.

### The Serena Way

**Step 1: Understand the surface area**

```
Using Serena, list the outline of every file in the src/controllers/ directory.
For each file, list only the method names and their HTTP verb annotations.
I want to understand the full scope of write operations across the API.
```

Serena reads the outlines of all 14 files without reading their full contents. The agent returns a structured summary: controller names, method names, and their verbs. You have a complete picture in one response.

**Step 2: Understand the existing pattern**

```
Using Serena, find the definition of any method in the controllers that already 
has logging. Show me its full implementation so I can use it as the reference pattern.
```

The agent finds the closest existing example — not by guessing, but by symbol lookup. You now have an established pattern to follow.

**Step 3: Implement consistently**

```
Using Serena, add audit logging to the following methods in UserController:
createUser, updateUser, deleteUser.

Use this pattern: [paste the reference implementation from Step 2]

The audit log call should go immediately after the authorisation check and
before the service call. Do not change any other logic.
```

Serena edits each method body at the symbol level — inserting code precisely, without touching unrelated methods in the same file.

You repeat Step 3 for each controller, using the same pattern reference. The result is a consistent, reviewable set of changes.

> **Take:** The value here is twofold. First, the outline scan gives the agent (and you) an accurate scope without reading 14 full files. Second, symbol-level insertion means the change is surgical — each method body is edited precisely, with no risk of accidentally modifying adjacent code.

---

## Use Case 3 — Navigating and Onboarding to an Unfamiliar Codebase (10 min)

### The Problem

You join a project midway through. The codebase has been developed for 18 months. There are no architecture diagrams. The README says "standard layered architecture." You need to implement a new feature, but you don't know where to start — which layer owns what, how data flows from the API to the database, which abstractions exist.

### The Serena Way

**Understanding the top-level structure:**

```
Using Serena, give me an outline of the top-level directories and their 
entry-point files. For each entry-point, list the exported symbols 
(classes and functions).
```

The agent maps the project structure at the symbol level — not just folder names, but what each module actually exposes.

**Tracing a data flow:**

```
Using Serena, trace the flow for a typical POST /orders request.
Start from the controller method that handles it, follow it to the service,
then to the repository. Show me the symbol definitions at each layer.
```

The agent follows the symbol chain: controller method → service call → repository call. It shows you the actual method signatures at each step. In 2 minutes you understand the data flow that would have taken 30 minutes to trace manually.

**Understanding an unfamiliar abstraction:**

```
Using Serena, find the definition of IOrderRepository.
Then show me all the classes that implement it and their key method implementations.
```

You understand the abstraction and every concrete implementation — without opening a single file yourself.

> **Take:** Onboarding to a large codebase used to mean days of file browsing, grepping, and gradually building a mental model. Serena compresses this significantly because it can answer structural questions about the code directly. The mental model that took two days now takes two hours.

---

## Use Case 4 — Targeted Refactoring Without Regression Risk (10 min)

### The Problem

A code review surfaces a pattern: the OrderService has three methods that all start with the same null-check boilerplate. The reviewer asks for the pattern to be extracted into a guard method. You need to:

1. Identify the three methods
2. Extract the common guard pattern
3. Replace the boilerplate in each method with a call to the new guard
4. Verify nothing else changed

Without Serena, this is the kind of refactor developers postpone — the risk of regression feels higher than the benefit.

### The Serena Way

**Step 1: Read the relevant methods only**

```
Using Serena, show me the full bodies of these methods in OrderService:
createOrder, updateOrder, cancelOrder.
```

Serena reads exactly those three method bodies — nothing else in the file. You see the pattern clearly.

**Step 2: Extract the guard**

```
The following null-check pattern appears in all three methods:
[paste the repeated block]

Using Serena, insert a new private method called validateOrderInput after 
the last constructor in OrderService, with this implementation:
[paste the extracted guard logic]
```

Serena inserts the new method at the correct position in the class, without touching anything else.

**Step 3: Replace the boilerplate**

```
Using Serena, replace the following block in createOrder, updateOrder, 
and cancelOrder with a call to this.validateOrderInput(input):
[paste the original boilerplate]
```

Three targeted replacements. The rest of the class is untouched.

**Step 4: Verify scope**

```
Using Serena, find all references to validateOrderInput.
It should only be called from createOrder, updateOrder, and cancelOrder.
If it is referenced anywhere else, flag it.
```

Scope verification in one query. If no unexpected references exist, the refactor is complete and bounded.

> **Take:** This four-step pattern — read targeted symbols, insert, replace, verify scope — works for any extract-method refactor. The key is that each step is surgical: Serena reads and edits only what was asked. The surrounding code is never touched, and the final verification step gives you confidence before you commit.

---

## Use Case 5 — Deleting Dead Code Safely (10 min)

### The Problem

During a dependency audit, you discover that `LegacyEmailFormatter` — a class written two years ago — was replaced by `EmailTemplateEngine` in the last major refactor. The original class was never deleted. It has 200 lines, several helper methods, and its own test file.

Before deleting it, you need to know: is anything still calling it? The class name appears in the codebase in three places — but are they active call sites, or are they also legacy dead code?

### The Serena Way

```
Using Serena, find all references to LegacyEmailFormatter across the entire project.
Include references in test files, configuration files, and import statements.
```

The agent returns every reference — with file paths and the context of each reference. You review the list.

**Scenario A: all references are in the legacy test file and one import chain**

```
Using Serena, confirm that LegacyEmailFormatterTests only references 
LegacyEmailFormatter and has no other dependencies outside the legacy module.
```

If confirmed, you can safely delete both the class and its test file. No other code is affected.

**Scenario B: one reference in an active service**

The reference graph reveals that `NotificationService` still imports `LegacyEmailFormatter` for one edge-case email type that was never migrated. You now know the deletion requires a migration step — not just a delete.

> **Take:** The difference between "I think this is dead code" and "I have verified this is dead code" is the reference graph. Serena makes that check instant and complete. Teams that use this regularly find that their dead code audits actually complete — instead of being postponed indefinitely because the risk of being wrong feels too high.

---

## Use Case 6 — Preparing a Pull Request Summary From Symbols Changed (5 min)

### The Problem

You have just completed a feature. It touched 12 files across the service, repository, controller, and test layers. Writing a useful PR description means explaining what changed at the *logical* level — not just listing files.

### The Serena Way

```
Using Serena, list all the symbols (classes and methods) I have modified 
or added in the following files: [list of changed files].

Group them by layer: controller, service, repository, tests.
Then write a PR description that explains the changes in terms of 
what behaviour was added or modified, not which files were edited.
```

The agent reads the symbol outlines of the changed files, groups the symbols by architectural layer, and produces a structured PR description that reads at the right level of abstraction.

The reviewer understands what changed — not just where.

---

## Bringing It Together: A Mental Model for When to Use Serena

Not every task needs Serena. Here is a practical heuristic:

| Task | File tools sufficient? | Use Serena? |
|---|---|---|
| Write a new isolated function | Yes | No |
| Rename a symbol used in 2–3 places | Probably | Optional |
| Rename a symbol used in 10+ places | No — too risky | Yes |
| Implement a feature touching 5+ files | Marginal | Yes |
| Understand a data flow through multiple layers | No | Yes |
| Find dead code safely | No | Yes |
| Add consistent behaviour to many methods | No | Yes |
| Onboard to an unfamiliar module | No | Yes |

The pattern: **when correctness requires knowing the full picture, use Serena**.

---

## The Bigger Picture: What Serena Changes for Teams

Individual use of Serena saves time on hard tasks. At team scale, it changes something more structural.

**Refactoring becomes routine.**

When safe renaming and targeted symbol replacement are easy, teams stop postponing refactors. Technical debt that accumulated because "it's too risky to change" becomes approachable. The codebase improves incrementally rather than in risky big-bang cleanups.

**Onboarding accelerates.**

New team members can answer their own structural questions about the codebase in minutes rather than days. They become productive faster, and they ask fewer questions that interrupt senior developers.

**AI output becomes more trustworthy.**

When the AI agent can trace references and verify scope, the quality of its output in complex tasks improves materially. Developers trust it more, delegate more, and spend their review time on logic rather than checking "did it miss any call sites?"

> Serena doesn't change what AI agents can imagine. It changes what they can *know* — about your specific codebase, at the symbol level, with full reference visibility. That knowledge is what makes the difference between AI tooling that feels like a toy and AI tooling that feels like a colleague.

---

## Discussion

- Which of these use cases matches a recurring frustration in your current project?
- What is the riskiest refactor in your codebase right now — and how would the reference graph change your confidence in making it?
- If your AI agent had full symbol-level access to your codebase from day one, what would you ask it to do first?
