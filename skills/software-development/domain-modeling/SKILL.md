---
name: domain-modeling
description: "Sharpen domain terms, glossary entries, and ADR decisions."
version: 1.0.0
author: Hermes Agent (adapted from Matt Pocock's domain-modeling skill)
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [domain-modeling, glossary, adr, architecture, naming]
    related_skills: [grill-me, codebase-design, improve-codebase-architecture]
    upstream: https://github.com/mattpocock/skills
---

# Domain Modeling

## When to Use

- A fuzzy term needs a sharp, canonical definition;
- A glossary or ADR needs to be created or updated;
- During grilling or architecture work when naming decisions crystallize.

Maintain the project's domain language as a living asset: precise terms in `GLOSSARY.md`, and irreversible decisions in `docs/adr/`.

## Working Loop

1. Read the existing glossary sections and relevant ADRs before proposing names.
2. Challenge fuzzy or overloaded terms:
   - Is this a noun with a precise boundary, or a vague bucket?
   - Which distinctions matter to users and tests?
   - What is explicitly outside this term?
   - What edge case would break the definition?
3. Cross-reference the code (`search_files`, `read_file`) so terms match real behavior rather than aspirations.
4. Update `GLOSSARY.md` inline as soon as a term crystallizes. Create it lazily if it does not exist. Keep one canonical definition per term.
5. Record an ADR only when all three conditions hold:
   - the decision is hard to reverse;
   - it is surprising without context;
   - a real trade-off was made.

## Glossary Style

- Domain language only: no implementation details, file paths, or temporary plans.
- Prefer sharp examples: `Order` vs `OrderLine`, `delivered` vs `received`.
- Highlight relationships between terms and synonyms that must not be confused.
- Keep entries short; add detail only when it prevents a real misunderstanding.

## ADR Style

Use sequential names such as `docs/adr/0007-...md`. State the context, the decision, and the consequences. Do not rewrite history: supersede an old ADR with a new one.

## Hermes Notes

- Use `grill-me` to settle fuzzy requirements, updating the glossary during the session.
- Use `codebase-design` vocabulary for architecture terms; never drift into vague "service", "component", or "API" labels when a seam/module term is meant.
- If the project has `CONTEXT.md` instead of `GLOSSARY.md`, treat it as the glossary source.
