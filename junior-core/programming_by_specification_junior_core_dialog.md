# Programming by Specification with an AI Programming Assistant

## Table of Contents

- [0. Opening Dialog: Programming by Specification and Understanding the AI Assistant](#0-opening-dialog-programming-by-specification-and-understanding-the-ai-assistant)
- [1. Algorithms and Computational Methods — CS 312](#1-algorithms-and-computational-methods--cs-312)
- [2. Systems Architecture and Execution — CS 324](#2-systems-architecture-and-execution--cs-324)
- [3. Programming Languages and Abstractions — CS 330](#3-programming-languages-and-abstractions--cs-330)
- [4. Software Architecture, Design Patterns, and Validation — CS 340](#4-software-architecture-design-patterns-and-validation--cs-340)
- [5. Data Systems and Data Management — CS 352](#5-data-systems-and-data-management--cs-352)
- [6. AI Paradigms and Intelligent Components — CS 371](#6-ai-paradigms-and-intelligent-components--cs-371)
- [7. Final Cross-Dimensional Design Review](#7-final-cross-dimensional-design-review)

---

## Purpose of this Document

The purpose of this document is to give an example dialogue between a programmer and an AI programming assistant that illustrates how concepts from the six junior-core courses can guide the use of AI programming tools.

The underlying assumption is that the human programmer remains responsible for choosing the important abstractions, algorithms, architectures, representations, and validation criteria. The AI assistant can then generate code within those constraints.

This suggests a model of **programming by specification**: rather than asking an AI assistant to solve a vaguely stated programming problem, the programmer progressively constructs a specification informed by fundamental computer science concepts. The specification constrains the generated implementation and establishes how that implementation will be evaluated.

The goal is code that is **testable, maintainable, understandable, secure, privacy-respecting, reliable, and efficient**.

---

# 0. Opening Dialog: Programming by Specification and Understanding the AI Assistant

### CS 371: Understanding the AI Programming Assistant

- **Human:** Before we design the program, I want to establish how I will use you as an AI programming assistant. I will treat this process as **programming by specification**. My responsibility is to progressively specify the important properties of the solution before asking you to generate substantial code.

- **Human:** I have studied several major AI paradigms, including search, planning, logical reasoning, probabilistic reasoning, optimization, machine learning, and generative AI. Explain which of these are most useful for understanding what you can and cannot reliably do as a programming assistant.

- **Human:** In particular, help me distinguish between tasks for which you can reliably assist and tasks for which your output should be regarded as a plausible proposal requiring independent validation.

- **Human:** Explain the important consequences of using a generative AI system for programming. What characteristics of generative AI mean that apparently reasonable code, explanations, and design recommendations may nevertheless be incorrect?

- **Human:** What failure modes should I anticipate? Consider at least:
  - semantic errors in otherwise plausible code;
  - incorrect or invented APIs;
  - incorrect assumptions about libraries or execution environments;
  - unstated assumptions about requirements;
  - failure to consider boundary cases;
  - poor algorithmic complexity;
  - concurrency and resource-management errors;
  - security vulnerabilities;
  - privacy violations;
  - inappropriate architectural choices;
  - and tests that validate the generated implementation rather than independently validating the specification.

- **Human:** One concept I learned in AI is that **representation matters**. Explain how the representation and specification I provide you affect the solutions you are likely to generate.

- **Human:** I do not want "better prompting" to mean merely writing longer natural-language prompts. I want to use computer science abstractions to make the specification more precise. For example, I might identify a problem as shortest-path search over a weighted directed graph, specify transactional consistency requirements, define an abstract data type and its invariants, or specify an architectural boundary. Explain why specifications at this level are useful when working with an AI programming assistant.

- **Human:** Another AI concept is that an intelligent system can optimize an incomplete or incorrectly specified objective. Explain why asking you simply to "make the program work" is insufficient when I also care about maintainability, security, privacy, reliability, understandability, and resource use.

- **Human:** As we work, distinguish among:
  - facts you have high confidence in;
  - assumptions you are making;
  - design recommendations;
  - meaningful alternatives;
  - likely failure modes;
  - claims requiring external verification;
  - and claims that can be tested directly.

- **Human:** When possible, propose tests or experiments capable of **falsifying** your proposed solution rather than merely demonstrating examples where it works.

- **Human:** I will now step through six design dimensions that I will use to progressively construct the program specification:
  - algorithms and computational methods;
  - systems architecture and execution;
  - programming languages and abstractions;
  - software architecture, design patterns, and validation;
  - data systems and data management;
  - AI paradigms and intelligent components.

### Outcome

A shared understanding that AI-assisted development will proceed through **programming by specification**. The programmer uses CS knowledge to constrain the solution space and determine what constitutes acceptable evidence that generated software is correct.

---

# 1. Algorithms and Computational Methods — CS 312

### Algorithm Classes

- **Human:** I have experience with the following six algorithm classes:
  - Brute Force / Exhaustive Search
  - Divide and Conquer
  - Greedy Algorithms
  - Dynamic Programming
  - Graph Search / Traversal
  - Backtracking / Branch-and-Bound

- **Human:** The critical computational subproblems in this project are `subproblem x`, `subproblem y`, and `subproblem z`. Help me determine whether these are appropriate representations of the computational problems or whether they should be decomposed differently.

- **Human:** For `subproblem x`, it seems that `algorithm class i` or `algorithm class j` are the most appropriate. Talk me through the advantages and disadvantages of using these two algorithm classes. What other algorithm classes should I consider and why?

- **Human:** What type of data representation would be needed to use `algorithm class j` effectively?

- **Human:** What specific algorithms within that class should be considered? Compare:
  - correctness assumptions;
  - time complexity;
  - space complexity;
  - expected versus worst-case behavior;
  - and implementation complexity.

- **Human:** What characteristics of the actual workload would cause us to prefer one algorithm over another?

- **Human:** How will this algorithm choice constrain:
  - data structures;
  - memory usage;
  - opportunities for parallelism;
  - database access;
  - and the interfaces exposed to other program components?

### Algorithm Validation

- **Human:** Identify the correctness properties and invariants that the implementation must satisfy.

- **Human:** What edge cases or pathological inputs are particularly important?

- **Human:** Which claims can we establish analytically and which require empirical testing?

- **Human:** Specify correctness tests and performance experiments that could reveal that our algorithm choice or implementation is wrong.

### Outcome

A specification for each critical computational subproblem that identifies:

- problem representation;
- algorithm class;
- specific algorithm;
- required data representation;
- expected time and space complexity;
- important assumptions and invariants;
- and required correctness and performance validation.

---

# 2. Systems Architecture and Execution — CS 324

### Architectural Platform

- **Human:** My part of the project could run using `architectural platform x` or `architectural platform y`. Possible architectures might include a standalone application, client-server application, web service, distributed service, batch-processing system, streaming system, or on-device component.

- **Human:** Compare the architectures that are reasonable for this application in terms of:
  - latency;
  - throughput;
  - scalability;
  - availability;
  - failure recovery;
  - deployment complexity;
  - observability;
  - security;
  - privacy;
  - and resource consumption.

### Relationship to Algorithm Choices

- **Human:** Given the algorithms selected in CS 312, where should each computation execute?

- **Human:** Which computations should occur locally and which remotely?

- **Human:** Do network communication, synchronization, or data-transfer costs change any of our earlier algorithm choices?

- **Human:** Do any algorithms require shared state? If so, how should that state be managed?

### Processes and Concurrency

- **Human:** Which parts of the program should execute as:
  - separate processes;
  - threads;
  - asynchronous tasks;
  - GPU computations;
  - or sequential computations?

- **Human:** What can safely execute concurrently, and what operations must be ordered?

- **Human:** Identify potential:
  - race conditions;
  - deadlocks;
  - starvation;
  - resource contention;
  - and synchronization overhead.

- **Human:** What should happen when an individual process, thread, service, or machine fails?

### Resources and GPU Computation

- **Human:** What CPU, memory, storage, and network constraints are important?

- **Human:** Which computations could benefit from GPU execution?

- **Human:** For those computations, compare the computational benefit against memory constraints and the cost of transferring data between CPU and GPU memory.

### Security and Privacy

- **Human:** Identify the trust boundaries created by this systems architecture.

- **Human:** What data crosses each boundary?

- **Human:** What authentication, authorization, encryption, isolation, and least-privilege requirements follow from this architecture?

- **Human:** What happens if one component is compromised?

- **Human:** What privacy risks arise from transmitting, storing, caching, or logging information?

- **Human:** Which security properties can be tested, and which require architectural analysis or external review?

### Outcome

A systems specification identifying:

- deployment architecture;
- computational boundaries;
- process/thread/task structure;
- communication mechanisms;
- concurrency model;
- CPU/GPU allocation;
- resource constraints;
- failure and recovery behavior;
- trust boundaries;
- and security/privacy requirements.

---

# 3. Programming Languages and Abstractions — CS 330

### Language and Paradigm Selection

- **Human:** I could implement this system using `language A`, `language B`, or `language C`. Compare these choices in terms of:
  - type systems;
  - abstraction mechanisms;
  - memory management;
  - concurrency;
  - error handling;
  - functional programming support;
  - object-oriented programming support;
  - safety;
  - and compatibility with our systems architecture.

- **Human:** Which programming paradigms best fit the different parts of this problem? Consider procedural, object-oriented, functional, declarative, and other appropriate paradigms.

### Data Abstractions

- **Human:** Identify the important conceptual data types in our specification.

- **Human:** Which should be represented using:
  - primitive types;
  - records/structs;
  - classes and objects;
  - algebraic data types;
  - collections;
  - graphs;
  - streams;
  - or other abstractions?

- **Human:** What invariants should each abstraction enforce?

- **Human:** Which data should be mutable and which should be immutable?

- **Human:** Where should input validation occur?

### Process Abstractions

- **Human:** Which behaviors should be represented as functions, objects, modules, services, processes, threads, or asynchronous computations?

- **Human:** What interfaces should these abstractions expose?

- **Human:** What implementation details should they hide?

### Types and Correctness

- **Human:** Which potential errors can we make impossible or more difficult through appropriate use of the language's type system?

- **Human:** Where should we introduce domain-specific types rather than generic strings, integers, lists, or dictionaries?

- **Human:** Which properties can be enforced statically and which require runtime validation?

### Parsing and Representation

- **Human:** Does the program consume a configuration language, command language, query language, structured document, or other syntax that should be explicitly parsed?

- **Human:** If so, should parsing be separated from interpretation or execution?

- **Human:** Would an intermediate representation make the implementation easier to reason about and test?

### Outcome

A programming-language specification identifying:

- implementation language(s);
- programming paradigms;
- major data abstractions;
- process abstractions;
- module boundaries;
- interfaces;
- invariants;
- type requirements;
- and appropriate static and runtime checks.

---

# 4. Software Architecture, Design Patterns, and Validation — CS 340

### Software Architecture

- **Human:** Given our systems architecture and programming abstractions, how should the software itself be organized?

- **Human:** Compare appropriate architectures such as:
  - simple modular architecture;
  - layered architecture;
  - MVC;
  - hexagonal / ports-and-adapters architecture;
  - event-driven architecture;
  - pipeline architecture;
  - plugin architecture;
  - or other architectures appropriate to the problem.

- **Human:** What advantages does each provide for this particular problem?

- **Human:** What complexity does each introduce?

- **Human:** Which architecture best isolates components that are likely to change?

- **Human:** Which architecture makes the important components easiest to test independently?

### Component Responsibilities

- **Human:** Decompose the program into components based on responsibilities rather than simply dividing the implementation into files.

- **Human:** What should each component know?

- **Human:** What should each component be responsible for doing?

- **Human:** What dependencies should exist between components?

- **Human:** Where should interfaces, dependency inversion, or dependency injection be used?

### Software Design Patterns

- **Human:** I am familiar with the Gang of Four categories of design patterns:
  - Creational Patterns
  - Structural Patterns
  - Behavioral Patterns

- **Human:** For the components we have identified, I think `pattern i` and `pattern j` may be appropriate. Explain the particular design problem each pattern would solve.

- **Human:** Talk me through the advantages and disadvantages of applying these patterns here.

- **Human:** What other patterns should I consider?

- **Human:** What simpler design could solve the same problem without introducing the pattern?

- **Human:** If I choose `pattern i` and `pattern j`, how will those choices constrain the design of other components?

- **Human:** Are we using these patterns because they solve an actual variability, coupling, or responsibility problem, or are we introducing unnecessary abstraction?

### Maintainability and Evolution

- **Human:** What aspects of the requirements are most likely to change?

- **Human:** Which changes should the architecture allow us to make without modifying unrelated components?

- **Human:** Where should variability be encapsulated?

- **Human:** Identify sources of tight coupling that could make future changes expensive.

- **Human:** What technical debt are we deliberately accepting?

### Validation and Testing

- **Human:** Develop a testing strategy that includes the appropriate combination of:
  - unit tests;
  - component tests;
  - integration tests;
  - end-to-end tests;
  - property-based tests;
  - performance tests;
  - security tests;
  - and failure/recovery tests.

- **Human:** Which components should be testable independently of the database, network, filesystem, GPU, or AI model?

- **Human:** Where are mocks, fakes, stubs, or other test doubles appropriate, and where could they hide important integration problems?

- **Human:** Trace important requirements and invariants from the specification to tests that independently verify them.

- **Human:** Because you will generate both implementation code and some tests, make sure the tests do not simply reproduce assumptions made in the generated implementation.

### Outcome

A software-design specification identifying:

- software architecture;
- component responsibilities;
- interfaces and dependencies;
- selected design patterns and their rationale;
- anticipated sources of change;
- maintainability requirements;
- validation strategy;
- and acceptance criteria for AI-generated code.

---

# 5. Data Systems and Data Management — CS 352

### Data Requirements and Modeling

- **Human:** Identify the data that must persist and the data that can remain transient.

- **Human:** What entities, relationships, keys, constraints, and invariants characterize the persistent data?

- **Human:** What queries and updates will dominate system usage?

- **Human:** What are the expected data volumes and rates of change?

### Selecting Data Systems

- **Human:** Compare the appropriate use of:
  - relational databases;
  - document databases;
  - key-value stores;
  - graph databases;
  - vector databases;
  - data warehouses;
  - object/file storage;
  - and combinations of these systems.

- **Human:** What characteristics of our problem favor each alternative?

- **Human:** What guarantees or capabilities would we gain or lose?

### Transactions and Concurrency

- **Human:** Which operations must be atomic?

- **Human:** What consistency guarantees does the application actually require?

- **Human:** Where can stale or eventually consistent data be tolerated?

- **Human:** What happens when concurrent processes modify the same information?

- **Human:** What happens if an operation fails partway through?

### Performance, Scale, and Reliability

- **Human:** What indexes are required by our expected queries?

- **Human:** Where would caching help?

- **Human:** Under what conditions would partitioning, replication, sharding, or distributed storage become necessary?

- **Human:** How do those decisions affect the consistency and failure assumptions established earlier?

### Data Security and Privacy

- **Human:** What authorization should apply to different data?

- **Human:** Which controls should be enforced by the application and which by the data system itself?

- **Human:** What information should never appear in logs, caches, AI prompts, embeddings, or backups?

- **Human:** What retention and deletion requirements should the design support?

### Outcome

A data-system specification identifying:

- conceptual data model;
- storage technologies;
- schema;
- constraints;
- indexes;
- transaction requirements;
- consistency guarantees;
- concurrency behavior;
- scaling/recovery strategy;
- and data-security/privacy requirements.

---

# 6. AI Paradigms and Intelligent Components — CS 371

The opening CS 371 dialogue established how we should reason about the **AI programming assistant**. We now use the second part of CS 371 knowledge to decide whether and how AI should appear **inside the software being built**.

### Is AI Appropriate?

- **Human:** For `subproblem x`, do we actually need an AI algorithm?

- **Human:** Could the problem be solved more reliably using a conventional algorithm, rules, database query, optimization procedure, or deterministic computation?

- **Human:** What capability do we gain by introducing AI, and what uncertainty or new failure modes do we introduce?

### Select the AI Paradigm

- **Human:** I have studied AI paradigms including:
  - search;
  - planning;
  - logical reasoning;
  - probabilistic reasoning;
  - optimization;
  - machine learning;
  - and generative AI.

- **Human:** Which paradigm best matches the structure of this subproblem?

- **Human:** What representation does that paradigm require?

- **Human:** What assumptions does it make?

- **Human:** What are its characteristic strengths and failure modes?

### Compare Alternatives

- **Human:** Compare plausible AI and non-AI approaches to this subproblem.

- **Human:** Compare them in terms of:
  - correctness or accuracy;
  - predictability;
  - required data;
  - robustness;
  - explainability;
  - computational cost;
  - latency;
  - and maintainability.

### AI as a Software Component

- **Human:** Precisely what responsibility should the AI component have?

- **Human:** What decisions should remain deterministic?

- **Human:** Should the AI produce information, make a recommendation, make a decision, or execute an action?

- **Human:** Where should human approval be required?

- **Human:** What data, tools, and services should the AI component be permitted to access?

- **Human:** What architectural boundaries should prevent the AI component from exceeding its intended authority?

### AI Validation

- **Human:** Define what constitutes acceptable AI behavior before selecting or implementing the model.

- **Human:** What evaluation data or experiments should we use?

- **Human:** Which measures are appropriate, including accuracy, false-positive/false-negative rates, robustness, calibration, fairness, latency, computational cost, and resource use?

- **Human:** What adversarial, unusual, or out-of-distribution cases should we test?

- **Human:** Which failures can be automatically detected, and which require human judgment?

### Outcome

An AI-component specification identifying:

- whether AI is appropriate;
- selected AI paradigm;
- problem representation;
- specific algorithm/model where appropriate;
- division between AI and deterministic components;
- authority and access boundaries;
- data requirements;
- expected failure modes;
- and evaluation criteria.

---

# 7. Final Cross-Dimensional Design Review

- **Human:** We have now specified the system using concepts from all six core areas. Before generating code, review the complete specification for inconsistencies.

- **Human:** Check specifically:
  - whether the systems architecture supports our algorithm choices;
  - whether our data representations support the algorithms;
  - whether our programming language adequately expresses the desired abstractions;
  - whether the software architecture and design patterns complement rather than fight the systems architecture;
  - whether the data systems provide the required consistency, performance, security, and privacy properties;
  - and whether AI components have the data and architectural support they require.

- **Human:** Identify assumptions that remain unvalidated.

- **Human:** Identify places where one of our choices improves one property at the expense of another—for example, performance at the expense of maintainability, availability at the expense of consistency, or convenience at the expense of security.

- **Human:** For every major requirement, establish traceability:

  **requirement → abstraction → design decision → implementation component → validation**

- **Human:** Identify which requirements can be verified automatically and which require analysis, experimentation, external information, or human judgment.

- **Human:** Now produce a consolidated specification. Do **not** generate implementation code yet.

- **Human:** Once I have reviewed and approved that specification, generate the implementation and its tests. Keep the implementation traceable to the specification, and identify where each important abstraction and design decision appears in the generated code.

## Final Outcome

The interaction is deliberately **not**:

**problem → prompt → AI-generated code**

Instead, the junior core equips the programmer to use:

**problem → CS abstractions → specification → design constraints → validation criteria → AI-generated implementation → verification**

In this model, **programming by specification** does not mean that the programmer must specify every line of code. It means that the programmer retains responsibility for the decisions that determine what a good program *is*, while using the AI assistant to explore alternatives and automate increasingly large portions of the implementation.
