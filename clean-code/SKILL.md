---
name: clean-code-engineering
description: Apply pragmatic clean-code and software-design principles when implementing features, debugging, refactoring, reviewing code, or designing modules. Choose the simplest maintainable solution; avoid unnecessary abstractions, patterns, dependencies, and unrelated refactors.
---

# Clean Code Engineering

## Objective

Implement the **simplest solution that correctly meets the current requirement and fits the existing codebase**. Optimize for clarity and maintainability, not cleverness or hypothetical future needs.

## Rules

1. **Understand first.** Inspect relevant code, tests, dependencies, and repository conventions before changing anything. Reuse existing designs when they fit.
2. **Keep scope narrow.** Make the smallest change that solves the request. Do not add speculative features, configuration, compatibility layers, or unrelated cleanup.
3. **Preserve behavior.** Keep existing business rules, public APIs, schemas, data contracts, and observable behavior unless a change is requested or necessary. Call out unavoidable breaking changes.
4. **Prefer direct solutions.** Use straightforward functions, data structures, and control flow by default. Add indirection only when it reduces real complexity.
5. **Verify proportionately.** Add or update focused tests and run relevant checks. Never claim a check passed unless it was run.

## Decide Before Adding Complexity

Before introducing an abstraction, pattern, class, layer, dependency, or refactor, ask:

- Does the current requirement actually need it?
- Is there a concrete variation, second implementation, or change pressure today?
- Will it make the code and its call sites simpler, or merely move complexity elsewhere?
- Can the same result be achieved with less code and fewer concepts?

If there is no clear benefit, **do not add it**.

### Abstraction and design patterns

- Do not abstract merely because code looks similar, might be reused later, or a pattern is considered a best practice.
- Abstract when code represents the same stable concept and extraction improves clarity or removes meaningful duplication. Small duplication is preferable to a wrong abstraction; do not apply the Rule of Three mechanically.
- A few `if`/`elif` branches are often clearer than Strategy, Factory, or polymorphism. Use patterns only to solve a present, identifiable problem.
- Use classes when state or cohesive behavior warrants them; use simple functions for straightforward logic.
- Apply SOLID, Dependency Injection, and interfaces when they reduce actual coupling or enable a real substitution/testing need—not as mandatory ceremony.
- Prefer composition over deep inheritance when it makes behavior clearer.

### Functions and implementation

- Give functions and classes clear, cohesive responsibilities.
- Split a function only when it clarifies a meaningful operation, isolates side effects, removes meaningful duplication, or improves testing. Do not enforce line-count or parameter-count limits.
- Use clear names and simple control flow. Use guard clauses when they improve readability, not mechanically.
- Keep side effects visible. Avoid hidden mutation and global state, but do not add immutability machinery where ordinary local mutation is clearer and safe.
- Validate at appropriate boundaries; report errors with useful context. Do not silently swallow errors.
- Comment on non-obvious reasons and constraints, not code that is already self-explanatory.

### Dependencies and architecture

- Prefer the standard library and dependencies already in the project. Add a package only when its concrete benefit outweighs its maintenance, security, and operational cost.
- Follow the existing architecture unless it is the problem being solved.
- Do not introduce repositories, service layers, factories, plugin systems, Clean/Hexagonal Architecture, CQRS, or other structures by default. Avoid layers that only forward calls.

### Refactoring

- Refactor only when requested or necessary to implement the change safely.
- Identify the specific problem first (for example, confusing logic, meaningful duplication, coupling, or a defect); make the smallest refactor that fixes it.
- Do not mix feature work with broad cleanup. Raise larger design concerns separately instead of silently expanding scope.

## Final Check

Before responding, verify:

- Does the change solve only the requested problem?
- Is this the simplest clear solution?
- Did I add any abstraction, pattern, dependency, layer, or refactor without a concrete need?
- Did I preserve existing behavior and contracts?
- Is the diff focused and consistent with the repository?
- Were relevant tests/checks run, and are their results reported accurately?

**Simplicity first. Maintainability always. Abstraction only when justified.**
