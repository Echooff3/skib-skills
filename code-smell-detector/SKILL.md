---
name: code-smell-detector
description: "Detect and diagnose code smells in source code. Given code or a file, identifies smells by category, explains why each is problematic, and recommends specific refactorings. Use when: code smell, code review, refactoring advice, long method, large class, duplicate code, dead code, feature envy, data clumps, god class, spaghetti code, technical debt, code quality, clean code, smell check, review my code."
argument-hint: "Paste code or describe the area to analyze"
---

# Code Smell Detector

Analyzes code to identify smells — surface indicators that usually point to deeper design problems (Kent Beck / Martin Fowler). A smell is quick to spot and often leads to valuable refactoring, but doesn't always indicate a problem. Context matters.

## When to Use

- Review code for quality issues before merging
- Identify refactoring opportunities in existing code
- Teach team members to recognize common smells
- Assess technical debt in a codebase

## Procedure

### Step 1: Get the Code

If the user provides a file path, read it. If they paste code, use that directly. If they say "check my code" without specifics, ask what file or area to analyze.

### Step 2: Scan for Smells by Category

Check each category systematically. Report only smells actually found — do not list clean categories.

---

## Smell Catalog

### Bloaters — Code that has grown too large

| Smell | Detection Signal | Refactoring |
|-------|-----------------|-------------|
| **Long Method** | Method > ~20 lines; does multiple things; needs comments to explain sections | Extract Method, Replace Temp with Query, Decompose Conditional |
| **Large Class** | Class has too many fields, methods, or responsibilities; hard to summarize in one sentence | Extract Class, Extract Subclass, Extract Interface |
| **Long Parameter List** | Method takes > 3-4 parameters | Introduce Parameter Object, Preserve Whole Object, Replace Parameter with Method Call |
| **Primitive Obsession** | Uses primitives instead of small objects for simple tasks (money, ranges, phone numbers) | Replace Data Value with Object, Replace Type Code with Class/Subclass/Strategy |
| **Data Clumps** | Same group of variables appears together in multiple places | Extract Class, Introduce Parameter Object |

### Object-Orientation Abusers — Misapplied OO principles

| Smell | Detection Signal | Refactoring |
|-------|-----------------|-------------|
| **Switch Statements** | Complex switch/if-else on type codes; same switch in multiple places | Replace Conditional with Polymorphism, Replace Type Code with Subclass |
| **Temporary Field** | Fields only set/used in certain circumstances; null checks around them | Extract Class, Introduce Null Object |
| **Refused Bequest** | Subclass uses little of inherited interface; overrides to no-op | Replace Inheritance with Delegation, Extract Subclass |
| **Alternative Classes with Different Interfaces** | Two classes do similar things but have different method names | Rename Method, Extract Superclass, Merge classes |

### Change Preventers — Changes ripple across the codebase

| Smell | Detection Signal | Refactoring |
|-------|-----------------|-------------|
| **Divergent Change** | One class is changed for many different reasons | Extract Class (one per axis of change) |
| **Shotgun Surgery** | One change requires edits in many classes | Move Method, Move Field, Inline Class |
| **Parallel Inheritance Hierarchies** | Creating a subclass in one hierarchy forces a subclass in another | Move Method, Move Field to collapse hierarchies |

### Dispensables — Removing them makes code cleaner

| Smell | Detection Signal | Refactoring |
|-------|-----------------|-------------|
| **Dead Code** | Unreachable code, unused variables/parameters/methods/classes | Delete it |
| **Duplicate Code** | Same or very similar code in multiple places | Extract Method, Extract Class, Pull Up Method, Template Method |
| **Lazy Class** | Class that does too little to justify its existence | Inline Class, Collapse Hierarchy |
| **Speculative Generality** | Abstract classes, hooks, parameters, or methods created "just in case" | Collapse Hierarchy, Inline Class, Remove Parameter |
| **Data Class** | Class with only fields and getters/setters, no behavior | Move behavior into the class, Encapsulate Field, Encapsulate Collection |
| **Comments (as deodorant)** | Long comments explaining what complex code does instead of making the code clear | Extract Method, Rename Method, Introduce Assertion |

### Couplers — Excessive coupling between classes

| Smell | Detection Signal | Refactoring |
|-------|-----------------|-------------|
| **Feature Envy** | Method uses more data/methods from another class than its own | Move Method, Extract Method |
| **Inappropriate Intimacy** | Classes access each other's private internals | Move Method, Move Field, Extract Class, Hide Delegate |
| **Message Chains** | `a.getB().getC().getD().doSomething()` | Hide Delegate, Extract Method, Move Method |
| **Middle Man** | Class delegates most of its work to another class | Remove Middle Man, Inline Method |

---

### Step 3: Assess Severity

For each smell found, rate it:

| Severity | Meaning |
|----------|---------|
| 🔴 **High** | Actively causing bugs, blocking changes, or significantly hurting readability |
| 🟡 **Medium** | Will cause problems as code grows; worth addressing soon |
| 🟢 **Low** | Minor; acceptable in context or too small to warrant immediate action |

### Step 4: Report Findings

Format the response as:

```
## Code Smell Analysis

### [Category]: [Smell Name] — [Severity emoji]
**Where**: [file:line or code reference]
**What**: [brief description of what was found]
**Why it matters**: [concrete impact — not generic advice]
**Fix**: [specific refactoring with brief explanation]

[Repeat for each smell found]

### Summary
- X smells found (H high, M medium, L low)
- Top priority: [most impactful smell to fix first and why]
```

### Step 5: Context Check

Before reporting, verify:
- **Is it actually a smell?** Some long methods are fine. A data class backing a DB table is normal. Don't over-report.
- **Does the context justify it?** Performance-critical code, generated code, or test fixtures may legitimately look "smelly."
- **Is the fix worth it?** Don't recommend refactoring stable code nobody touches.

## Anti-Patterns in Smell Detection

- **Over-reporting**: Flagging every small method or class creates noise
- **Ignoring context**: Test code, scripts, and generated code have different standards
- **Prescribing without diagnosing**: Recommending refactorings without explaining the actual problem
- **Treating smells as bugs**: Smells are indicators, not defects — they require judgment
