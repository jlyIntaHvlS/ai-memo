---
name: codebase-design
description: "Design deep modules with small interfaces and clean seams."
version: 1.0.0
author: Hermes Agent (adapted from Matt Pocock's codebase-design skill)
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [architecture, modules, interfaces, seams, testability]
    related_skills: [domain-modeling, improve-codebase-architecture, test-driven-development]
    upstream: https://github.com/mattpocock/skills
---

# Codebase Design

## When to Use

- Designing or refactoring a module interface;
- Deciding where a test seam belongs;
- Reviewing architecture for shallow modules or leaked complexity.

Design modules for **testability** and **easy navigation** by an agent or a new engineer. Favor **deep modules**: small, stable interfaces hiding substantial complexity.

## Vocabulary

- **Module**: anything with an interface and an implementation — a function, class, package, or slice.
- **Interface**: everything a caller must know: types, invariants, errors, ordering, and performance promises.
- **Depth**: leverage at the interface. A deep module exposes little and does a lot.
- **Seam**: the place where an interface lets you swap an implementation or observe behavior in a test.
- **Adapter**: a concrete implementation behind a seam. One adapter is a hypothetical seam; two adapters make it a real seam.
- **Locality**: related behavior lives together, so a change touches one place.
- **Leverage**: how much useful behavior a small interface unlocks.

Use these terms consistently. Do not drift into vague "component", "service", "API", or "boundary" when you mean module or seam.

## Principles

1. **The deletion test**: if deleting this module makes the rest of the code more understandable, it was a pass-through. If deleting it spreads complexity everywhere, it was hiding real complexity.
2. **The interface is the test surface**: test through the public interface. If a test needs private internals, the interface or seam is wrong.
3. **Hide the messy part**: variants, flags, fallbacks, and format normalization belong behind the module, not repeated at call sites.
4. **Prefer a deep module to extracted pure helpers**: a pure function that makes tests easy but leaves the real callers buggy is shallow. Put the behavior where the bugs are.
5. **One adapter is hypothetical; two adapters make a seam real**: do not invent speculative interfaces with only tests as the second implementation.
6. **Dependencies point inward**: the domain module should not know about the UI, database, or transport.
7. **Design it twice**: for hard interfaces, produce two or three genuinely different candidate interfaces, compare them, then choose.

## Applying It

- Read the callers first; design from the outside in.
- Name the module after a concept in the domain glossary, not after the mechanism.
- Keep interfaces narrow; return errors/results explicitly rather than throwing ambiguous exceptions.
- If a test setup is huge, simplify the interface or introduce a real seam.

## Relationship To TDD

Decide the public interface and seam **before** writing tests. Then follow `test-driven-development`: failing test first, minimal implementation, behavior-preserving refactor. Broader refactoring belongs in the review stage, not mixed into behavior changes.
