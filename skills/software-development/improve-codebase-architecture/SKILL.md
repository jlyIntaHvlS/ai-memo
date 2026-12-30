---
name: improve-codebase-architecture
description: "Scan for deep-module refactors and grill the chosen one."
version: 1.0.0
author: Hermes Agent (adapted from Matt Pocock's improve-codebase-architecture skill)
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [architecture, refactoring, deep-modules, survey, report]
    related_skills: [codebase-design, grill-me, domain-modeling]
    upstream: https://github.com/mattpocock/skills
---

# Improve Codebase Architecture

Use when asked to find refactoring opportunities, improve codebase navigability, or reduce architectural friction.

Surface **deepening opportunities**: refactors that turn shallow modules into deep ones for better testability and agent navigability.

## When to Use

- The user asks where the codebase needs architectural cleanup;
- A change is repeatedly painful because logic is smeared across shallow modules;
- Before a major feature when the affected area is hard to test through its interface.

## Process

### 1. Scope Before Scanning

Practice YAGNI: recent changes are the best candidates because their interfaces will keep changing.

- If the user named a module or pain point, start there.
- Otherwise inspect `git log --oneline` for hot spots and let recently changed paths pull attention first.
- Read `GLOSSARY.md` / `CONTEXT.md` and relevant ADRs in the area before proposing names.
- For a broad sweep, use a fresh `delegate_task` explorer with read-only context.

### 2. Find Shallowness

Look for:

- Understanding one concept requires bouncing between many tiny modules;
- Interfaces nearly as complex as their implementations;
- Pure helpers extracted only for tests while bugs live in how callers use them;
- Modules leaking across seams or tightly coupled;
- Untested or hard-to-test areas.

Apply the **deletion test**: if deleting a module concentrates complexity, it is a deepening opportunity. If deleting it just moves code around, it was shallow.

### 3. Present Candidates As A Visual Report

Write a self-contained HTML file in the scratch/temp directory (never in the repo) and open it with `desktop_preview(action="open", url="<absolute path>")` or `MEDIA:` when appropriate.

Each candidate card includes:

- **Files** involved;
- **Problem** — the friction;
- **Solution** — what would change, in domain terms;
- **Benefits** — locality, leverage, and testability;
- **Before / after diagram** — hand-drawn CSS/SVG or Mermaid;
- **Recommendation strength** — `Strong`, `Worth exploring`, or `Speculative`.

End with a **Top recommendation** and ask which candidate to explore. Do not write interfaces yet.

### 4. Grill The Chosen Candidate

For the selected candidate, load `grill-me` and `domain-modeling`. Walk the decision tree: constraints, dependencies, module shape, what sits behind the seam, and which tests survive.

- If a new domain term crystallizes, update `GLOSSARY.md` inline.
- If a load-bearing reason rejects a candidate, offer an ADR when future explorers would otherwise re-suggest it.
- If exploring alternative interfaces, use `codebase-design`'s design-it-twice approach.

## Vocabulary

Use `codebase-design` terms exactly: module, interface, depth, seam, adapter, leverage, locality. Avoid vague substitutes like "component", "service", "API", or "boundary".
