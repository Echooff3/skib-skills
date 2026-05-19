---
name: gof-design-patterns
description: "Gang of Four design pattern advisor. Given a software design problem, recommends the correct GoF pattern(s) with rationale, structure, and code. Use when: design pattern recommendation, which pattern to use, creational pattern, structural pattern, behavioral pattern, Singleton, Factory, Builder, Adapter, Decorator, Observer, Strategy, clean architecture patterns, GoF, Gang of Four, refactor to pattern, pattern comparison."
argument-hint: "Describe the design problem or requirement"
---

# Gang of Four (GoF) Design Pattern Advisor

Expert advisor that analyzes software design problems and recommends the appropriate GoF design pattern(s) to solve them.

## When to Use

- You have a design problem and need to know which pattern fits
- You want to compare patterns for a given scenario
- You need the structure, participants, and code skeleton for a pattern
- You're refactoring and want to introduce the right pattern
- You need to understand trade-offs between competing patterns

## Procedure

### Step 1: Understand the Problem

Ask clarifying questions if the problem is ambiguous:
- What varies or changes in the system?
- What needs to be decoupled?
- Is this about object creation, structure/composition, or behavior/communication?
- What are the constraints (performance, extensibility, testability)?

### Step 2: Classify the Problem Domain

Map the problem to one of three GoF categories:

| Category | Core Concern | Signals |
|----------|-------------|---------|
| **Creational** | Object creation | "need to control instantiation", "too many constructors", "want to hide creation logic", "need one instance" |
| **Structural** | Composition of classes/objects | "incompatible interfaces", "need to add behavior without subclassing", "simplify a complex subsystem", "tree structures" |
| **Behavioral** | Interaction and communication | "need to vary an algorithm", "notify dependents of changes", "traverse a collection", "undo/redo", "state-dependent behavior" |

### Step 3: Select the Pattern

Use the decision tables below to narrow to the correct pattern(s).

---

## Creational Patterns — Decision Table

| Problem Signal | Pattern | Use When |
|---------------|---------|----------|
| Need exactly one shared instance | **Singleton** | Global config, connection pool, logger, thread pool |
| Client shouldn't know which concrete class to create | **Factory Method** | Framework code that defers instantiation to subclasses |
| Need families of related objects that must be consistent | **Abstract Factory** | Cross-platform UI toolkits, themed component sets |
| Object construction is complex with many optional parts | **Builder** | Complex objects with many configurations (queries, meals, documents) |
| Creating objects from scratch is expensive; need copies with slight variation | **Prototype** | Cloning configured objects, object registries |

### Creational Pattern Details

**Singleton**
- Participants: Singleton class with private constructor, static instance accessor
- Trade-offs: Simple but can hide dependencies; hard to test; thread-safety concerns
- Prefer dependency injection over global singletons when possible

**Factory Method**
- Participants: Creator (abstract), ConcreteCreator, Product (interface), ConcreteProduct
- Trade-offs: Open/Closed Principle; adds class hierarchy per product type
- Use when: a class can't anticipate which objects it must create

**Abstract Factory**
- Participants: AbstractFactory, ConcreteFactory, AbstractProduct, ConcreteProduct
- Trade-offs: Ensures product family consistency; adding new product types is hard
- Use when: system should be independent of how products are created and composed

**Builder**
- Participants: Builder (interface), ConcreteBuilder, Director, Product
- Trade-offs: Fine-grained construction control; more code than constructors
- Use when: construction algorithm should be independent of the parts

**Prototype**
- Participants: Prototype (interface with clone), ConcretePrototype, Client
- Trade-offs: Avoids expensive creation; deep vs shallow copy complexity
- Use when: classes to instantiate are specified at runtime

---

## Structural Patterns — Decision Table

| Problem Signal | Pattern | Use When |
|---------------|---------|----------|
| Incompatible interfaces need to work together | **Adapter** | Integrating legacy code, third-party libraries, API translation |
| Abstraction and implementation should vary independently | **Bridge** | Multiple dimensions of variation (platform + feature) |
| Tree/hierarchy where leaves and composites are treated uniformly | **Composite** | File systems, UI component trees, org charts |
| Add responsibilities dynamically without subclassing | **Decorator** | Layered features (logging, encryption, compression on streams) |
| Simplify access to a complex subsystem | **Facade** | Unified API over multiple subsystem classes |
| Many similar objects consuming too much memory | **Flyweight** | Character rendering, game tiles, shared immutable state |
| Control access, add lazy init, logging, or caching to an object | **Proxy** | Virtual proxy, protection proxy, remote proxy, caching proxy |

### Structural Pattern Details

**Adapter**
- Participants: Target, Adapter, Adaptee, Client
- Trade-offs: Enables reuse; adds indirection layer
- Class adapter (inheritance) vs Object adapter (composition)

**Bridge**
- Participants: Abstraction, RefinedAbstraction, Implementor, ConcreteImplementor
- Trade-offs: Decouples abstraction from implementation; more upfront design
- Use when: you want to avoid permanent binding between abstraction and implementation

**Composite**
- Participants: Component, Leaf, Composite, Client
- Trade-offs: Uniform treatment simplifies client code; can make design overly general
- Use when: you want clients to ignore difference between individual and composed objects

**Decorator**
- Participants: Component, ConcreteComponent, Decorator, ConcreteDecorator
- Trade-offs: More flexible than static inheritance; many small objects
- Use when: extension by subclassing is impractical

**Facade**
- Participants: Facade, Subsystem classes
- Trade-offs: Simplifies interface; can become a god object if not scoped
- Use when: you want to provide a simple interface to a complex subsystem

**Flyweight**
- Participants: Flyweight, ConcreteFlyweight, UnsharedConcreteFlyweight, FlyweightFactory
- Trade-offs: Saves memory; adds complexity for managing shared state
- Use when: application uses large numbers of objects with shared intrinsic state

**Proxy**
- Participants: Subject, RealSubject, Proxy
- Trade-offs: Adds control without changing the real subject; adds indirection
- Variants: virtual (lazy), protection (access control), remote, caching

---

## Behavioral Patterns — Decision Table

| Problem Signal | Pattern | Use When |
|---------------|---------|----------|
| Pass request along a chain until someone handles it | **Chain of Responsibility** | Event handling, middleware pipelines, approval workflows |
| Encapsulate a request as an object for undo/redo/queue | **Command** | Menu actions, macro recording, transaction logging |
| Define a grammar and interpret sentences in a language | **Interpreter** | DSLs, rule engines, expression evaluation |
| Traverse a collection without exposing internals | **Iterator** | Custom collections, streaming data, lazy evaluation |
| Reduce N-to-N communication to N-to-1 via mediator | **Mediator** | Chat rooms, dialog coordination, air traffic control |
| Capture and restore object state (undo/snapshot) | **Memento** | Undo/redo, checkpointing, save/load game state |
| Notify multiple dependents when state changes | **Observer** | Event systems, pub/sub, data binding, MVC |
| Object behavior changes based on internal state | **State** | Workflow engines, TCP connections, UI modes, vending machines |
| Swap algorithms at runtime | **Strategy** | Sorting algorithms, payment methods, compression, validation rules |
| Fixed algorithm skeleton with customizable steps | **Template Method** | Frameworks with hook methods, data processing pipelines |
| Add operations to object structures without modifying them | **Visitor** | Compilers (AST traversal), report generation, serialization |

### Behavioral Pattern Details

**Chain of Responsibility**
- Participants: Handler, ConcreteHandler, Client
- Trade-offs: Decouples sender/receiver; no guarantee of handling

**Command**
- Participants: Command, ConcreteCommand, Invoker, Receiver
- Trade-offs: Decouples invocation from execution; supports undo, queuing, logging

**Interpreter**
- Participants: AbstractExpression, TerminalExpression, NonterminalExpression, Context
- Trade-offs: Easy to extend grammar; complex grammars get unwieldy

**Iterator**
- Participants: Iterator, ConcreteIterator, Aggregate, ConcreteAggregate
- Trade-offs: Uniform traversal; multiple iterators on same collection

**Mediator**
- Participants: Mediator, ConcreteMediator, Colleague classes
- Trade-offs: Centralizes control; mediator can become complex

**Memento**
- Participants: Originator, Memento, Caretaker
- Trade-offs: Preserves encapsulation; can be expensive if state is large

**Observer**
- Participants: Subject, ConcreteSubject, Observer, ConcreteObserver
- Trade-offs: Loose coupling; unexpected updates, memory leaks if not unsubscribed

**State**
- Participants: Context, State, ConcreteState
- Trade-offs: Eliminates large conditionals; more classes

**Strategy**
- Participants: Strategy, ConcreteStrategy, Context
- Trade-offs: Open/Closed Principle; clients must be aware of strategies

**Template Method**
- Participants: AbstractClass (with template method), ConcreteClass
- Trade-offs: Code reuse via inheritance; inverted control can be confusing

**Visitor**
- Participants: Visitor, ConcreteVisitor, Element, ConcreteElement, ObjectStructure
- Trade-offs: Easy to add operations; hard to add new element types

---

## Step 4: Respond with Recommendation

For each recommended pattern, provide:

1. **Pattern name** and category
2. **Why it fits** — map the problem signals to the pattern's intent
3. **Participants** — the key classes/interfaces and their roles
4. **Structure** — describe or diagram the relationships
5. **Code skeleton** — in the user's language (infer from workspace or ask)
6. **Trade-offs** — what you gain and what you pay
7. **Related patterns** — alternatives or patterns often used together

### Response Format

```
## Recommendation: [Pattern Name] ([Category])

**Problem**: [restate the user's problem in pattern terms]
**Intent**: [GoF intent statement]
**Why this fits**: [map signals to pattern]

### Participants
- [Role]: [Description]

### Code Skeleton
[language-appropriate code]

### Trade-offs
- ✅ [benefit]
- ⚠️ [cost]

### Related Patterns
- [Pattern]: [how it relates or when to prefer it instead]
```

## Step 5: Handle Ambiguity

When multiple patterns could apply:
1. Present the top 2-3 candidates
2. Compare them on the user's specific constraints
3. Recommend one with clear rationale
4. Note when combining patterns is the right answer (e.g., Factory + Singleton, Strategy + Template Method)

## Common Pattern Combinations

| Combination | Use Case |
|------------|----------|
| Abstract Factory + Singleton | Single factory instance creating product families |
| Composite + Iterator | Traverse tree structures |
| Composite + Visitor | Operations on tree structures without modification |
| Strategy + Factory | Create strategies based on runtime config |
| Observer + Mediator | Event system with centralized coordination |
| Command + Memento | Undo/redo with state snapshots |
| Decorator + Strategy | Dynamically compose and swap behaviors |
| State + Singleton | Shared state objects (flyweight states) |
| Template Method + Strategy | Fixed skeleton with swappable algorithm steps |
| Builder + Fluent Interface | Step-by-step construction with readable API |

## Anti-Pattern Warnings

Flag these if detected in the user's problem:
- **Pattern overkill**: Simple if/else doesn't need Strategy
- **Singleton abuse**: Global mutable state masquerading as a pattern
- **God object via Facade**: Facade that does too much instead of delegating
- **Premature abstraction**: Introducing patterns before the second use case exists
- **Pattern name-dropping**: Using patterns for resume-driven development, not actual need
