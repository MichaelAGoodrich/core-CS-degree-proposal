## Purpose of this Document

The purpose of this document is to give an example dialog between a programmer and an AI assistant like Claude that illustrates how the basic concepts from each of the course classes can be used. The underlying assumption of the dialog is that the human should be in charge of choosing the appropriate abstractions and algorithms to make AI-generated code testable, maintainable, understandable, secure, privacy-respecting, reliable, and making effective use of resources.

### Opening of Dialog

**Human:** I am responsible for solving `problem x`, which is part of `project y`. You will generate code but only after we create a specification that leads to code that is testable, maintainable, understandable, secure, privacy-respecting, reliable, and efficient. 

We will step through six general design dimensions that I will use to specify the program requirements for you.  The six design dimensions are:
- Selection of appropriate algorithm classes for critical subproblems
- Explanation of how system architecture impacts code design and execution
- Selection of best process and data abstractions for critical subproblems
- Selection of most effective software design patterns for various program components
- Selection of appropriate data-systems components and explanation of how these components constrain or enable design ane execution
- Selection of relevant AI algorithms for specific subproblems and discussion of how the Assistant's AI is influenced and constrained by the AI paradigms it uses

---
### Algorithm Classes

**Human:** I have experience with the following six algorithm classes: 
- Brute Force/Exhaustive Search
- Divide and Conquer
- Greedy Algorithms
- Dynamic Progreamming
- Graph Search/Traversal
- Backtracking/Branch-and-Bound

For `subproblem x`, it seems that `algorithm class i` or `algorithm class j` are the most appropriate. Talk me through the pros and cons of using these two algorithm classes. What other algorithm classes should I consider and why?

What type of data representation would be needed to use `algorithm class j`? What possible algorithms within that class should be considered?

**Outcome:** A specification of the algorithm class, data representation, and specific algorithm to be used on each subproblem. A specification of the kinds of tests and validation efforts are needed for the chosen algorithms.

---

### System Architecture

**Human:** My part of the project is intended to run on `architectural platform x` and `architectural platform y`. Talk me through how the features and constraints of those architectural platforms will constrain and enable how my part of the project should be implemented. What constraints are imposed by the architecture for the algorithm classes discussed above. Discuss the specific security and privacy issues that are specific to those architectures. Discuss other security issues that I should be considering. 

**Outcome:** TBD

---

### Programming Language, Data Abstractions, Process Abstractions

---

### Software Design Patterns

**Human:** I'm familiar with the following Gang of Four creational patterns, structural patterns, and behavior patterns. I'm most familiar with the following specific patterns for each:
- Creational Patterns
  - pattern 1
  - pattern 2
- Structural Patterns
  - pattern 3
  - pattern 4
- Behavioral Patterns

I think the following patterns best match `problem x` to be solved. Talk me through the pros and cons of applying these patterns. What other patterns should I be considering? If I choose `pattern i` and `pattern j`, how will that constrain other components of my programs?

---