---
name: grill-me
description: "Grill the user frontier by frontier until the plan is clear."
version: 1.0.0
author: Hermes Agent (adapted from Matt Pocock's grilling / grill-me skills)
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [requirements, planning, design, interview, alignment]
    related_skills: [domain-modeling, codebase-design, improve-codebase-architecture]
    upstream: https://github.com/mattpocock/skills
---

# Grill Me

Use when a plan, design, architecture, or requirement is still fuzzy, when the user says "grill me", or before any substantial implementation whose shape is not settled.

## When to Use

- A plan, design, architecture, or requirement is still fuzzy;
- The user says "grill me" or asks to be interviewed;
- Before substantial implementation whose shape is not settled.

The goal is a shared design that is **settled**, not an implementation started early.

## Core Rule

**Walk the design tree one decision frontier at a time.** Do not ask the whole tree at once, and do not implement until the frontier is empty and the user confirms alignment.

- **Round 1**: Restate the goal and known constraints. Ask **only** the frontier questions — decisions that are settled enough to ask now.
- After each answer, recompute the frontier. Repeat until no unsettled decisions remain.
- End with a compact summary of the agreed design, open risks, and the next concrete step. Wait for confirmation before changing code.

A frontier question is one that is **dependent on already-settled decisions and not blocked by unresolved ones**. Ask the questions whose prerequisites are resolved; defer the rest to later rounds.

## Facts Are Your Job

Resolve anything discoverable before asking the user:

- Codebase facts: `search_files`, `read_file`, `terminal`.
- External facts: `web_search`, `web_extract`.
- Reasoning-heavy exploration: `delegate_task`.

Never ask the user a question you can answer yourself. If a fact is genuinely unavailable, say so and ask for it explicitly.

## Question Format

Number questions. Give each question your **recommended answer** and a one-line reason.

```
Q1: Should the new import write into the existing table or a new one?
    -> Recommend: reuse `orders`; the migration already carries the needed columns.
Q2: ...
```

If the user says "yes", "ok", or picks the recommendation, take it as settled. If they say "whatever" or "doesn't matter", mark the decision as non-load-bearing and proceed with the simplest option. Keep the user's language (reply in Chinese when they write Chinese).

## Coverage For Each Decision

For each unresolved decision, check:

- scope: what is in, and what is explicitly out;
- constraints: compatibility, data, performance, launch expectations;
- success criteria: what demonstrably changes for the user;
- shape: names, inputs, outputs, and behavior at the seam;
- failure behavior and edge cases;
- verification: how we will prove it works.

## Grill With Docs

When the project has `GLOSSARY.md` / `CONTEXT.md` or ADRs in `docs/adr/`, or the user says "grill with docs":

1. Read the relevant glossary and ADR entries first and use their vocabulary in every question.
2. When a term is fuzzy, sharpen it with the `domain-modeling` skill and update the glossary inline.
3. When a decision crosses an ADR conflict, surface it explicitly.
4. Offer an ADR only when a load-bearing rejection or decision would prevent future re-litigation.

## Stop Condition

Stop grilling when:

- every frontier question is answered;
- remaining assumptions are explicit and low-risk;
- the user confirms the summary.

**Do not start implementing before confirmation.** A good grilling session ends with a settled design, not a pile of code.
