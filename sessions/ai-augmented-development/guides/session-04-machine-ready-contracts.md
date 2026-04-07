# Session 4 — Pillar 1: Machine-Ready Contracts

> *The Input Layer* — If the Agent doesn't know exactly what to build, it will build something. You just won't like it.

---

## The Fundamental Problem With Requirements

Requirements in most teams look like this:

> *"Add a button that calculates the total."*

A human developer reads this, asks three questions, checks Figma, looks at a related PR, and figures it out.

An AI Agent reads this and generates — something. Probably something functional. Definitely something that reflects its assumptions about what "total" means, what the button should look like, what the error states should be, and what the API should return.

Those assumptions may or may not match yours. And you won't find out until review.

**Machine-Ready Contracts eliminate the assumption problem entirely.**

---

## What Is a Machine-Ready Contract?

A specification so precise that it:

1. Defines **behavior** as testable state transitions (not descriptions)
2. Defines **data** as exact structures with types, validations, and error shapes
3. Leaves **zero room** for interpretation

The Agent should be able to read the contract and begin implementing without asking a single architectural question.

---

## The Two Components

### Component 1 — Gherkin Specification (Behavioral Contract)

Gherkin is a human-readable, machine-parseable format for describing behavior using `Given/When/Then`:

```gherkin
Feature: Basic Calculator Operations

  Scenario: Adding two positive integers
    Given the calculator is running
    And the first number input is 5
    And the second number input is 3
    When the "Add" button is clicked
    Then the result displayed on the screen should be 8

  Scenario: Division by zero
    Given the calculator is running
    And the first number input is 10
    And the second number input is 0
    When the "Divide" button is clicked
    Then an error message "Cannot divide by zero" should be displayed
    And the result field should remain empty
```

Every scenario is a **testable state transition**. Not a description of a feature — a definition of expected behavior.

> **Key insight:** Gherkin written this way becomes your Playwright test suite in Pillar 5 with almost no additional work.

---

### Component 2 — JSON Schema (Data Contract)

The Gherkin defines *what happens*. The JSON Schema defines *what the data looks like*:

**API Contract** (`POST /api/calculate/add`):
```json
{
  "endpoint": "/api/calculate/add",
  "method": "POST",
  "requestSchema": {
    "type": "object",
    "properties": {
      "number1": { "type": "integer" },
      "number2": { "type": "integer" }
    },
    "required": ["number1", "number2"]
  },
  "responseSchemas": {
    "200_Success": {
      "properties": {
        "result": { "type": "integer" }
      }
    },
    "400_Error": {
      "properties": {
        "errorCode": { "enum": ["INVALID_INPUT", "OVERFLOW"] },
        "message": { "type": "string" }
      }
    }
  }
}
```

**React Component State Contract** (`<CalculatorComponent>`):
```json
{
  "component": "Calculator",
  "stateSchema": {
    "inputA": { "type": "string" },
    "inputB": { "type": "string" },
    "currentOperation": { "enum": ["add", "subtract", "multiply", "divide"], "default": "add" },
    "displayResult": { "type": "number", "default": 0 },
    "errorMessage": { "type": ["string", "null"], "default": null }
  }
}
```

The Agent uses the API contract to build the correct Controller and DTOs. It uses the state schema to structure the React component's internal state with hooks correctly.

---

## Why This Changes Everything

Without a contract, the Agent guesses:
- What error codes should look like
- Whether the response is `{ result: 8 }` or `{ value: 8 }` or `{ data: { result: 8 } }`
- What happens when inputs are invalid
- What the component state shape should be

With a contract, the Agent implements. It doesn't decide.

> **The contract is not documentation. It is the specification that drives the entire pipeline — from code generation to E2E tests.**

---

## The Process: From Story to Contract

This is where the senior developer's value becomes architectural:

```
Vague Story → Clarifying Questions → Edge Cases → Gherkin Scenarios → JSON Schemas
```

1. Take the user story
2. Ask: *what are all the ways this can succeed?*
3. Ask: *what are all the ways this can fail?*
4. Write a Gherkin scenario for each answer
5. Define the exact data structures required

The AI can assist with this process too — but the human must validate every scenario and every schema. **This is the decision-making that machines cannot replace.**

---

## Common Mistakes to Avoid

**Mistake 1: Writing Gherkin as prose**
Bad: `Then the user should see something indicating success`
Good: `Then a success toast with the message "Calculation complete" should be visible for 3 seconds`

**Mistake 2: Omitting error scenarios**
Happy path coverage is not enough. Every edge case that isn't specified is an assumption the Agent will make.

**Mistake 3: Leaving data types ambiguous**
Bad: `number1` (is it a string from an input field? an integer? a float?)
Good: `"number1": { "type": "integer", "minimum": -999999, "maximum": 999999 }`

---

## Take-Away From This Session

Writing a Machine-Ready Contract takes more time upfront than writing a ticket.

That time is paid back many times over — in fewer review cycles, fewer surprises, fewer production bugs, and a test suite that writes itself.

> **The contract is not overhead. The contract is the work.**

---

## Hands-On

Take one of your current backlog items and:
1. Write 3 Gherkin scenarios for it (happy path + 2 edge cases)
2. Define the API request/response schema as JSON
3. Define the component state shape

Notice how many questions you have to answer to do this. Those are questions the Agent would have answered incorrectly without the contract.

---

## Discussion

- What's the most common source of "that's not what I meant" during code review in your team?
- How much of your current requirements process would need to change to produce contracts like these?
