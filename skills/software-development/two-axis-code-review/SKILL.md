---
name: two-axis-code-review
description: "Review diffs on separate Standards and Spec axes."
version: 1.0.0
author: Hermes Agent (adapted from Matt Pocock's code-review skill)
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [code-review, standards, spec, quality, pre-commit]
    related_skills: [test-driven-development, codebase-design, requesting-code-review]
    upstream: https://github.com/mattpocock/skills
---

# Two-Axis Code Review

## When to Use

- Before handing a change to the code inspector for `[REVIEW-PASS]`;
- Reviewing a branch, diff, or uncommitted change on request;
- After a fix to confirm the change still matches its spec.

Review a change on **two independent axes** and report them separately. Do not merge the axes or let one hide the other.

## 1. Pin The Fixed Point

Find the base commit (`git merge-base HEAD origin/main`, or the branch point the user names). Review the diff from that fixed point to the current working tree. State the exact base SHA and the files in scope.

## 2. Gather The Two Inputs

**Standards** — what good code means in this repo:

- `AGENTS.md`, `CONTRIBUTING.md`, README, lint/format configs;
- repo review guidelines if present;
- the smell baseline below when the repo has no standards doc.

**Spec** — what the change was supposed to do:

- the original issue, ticket, kanban card, or plan;
- the user's explicit acceptance criteria.

If the spec is missing, say so before reviewing.

## 3. Run Two Parallel Reviews

Spawn two read-only subagents with `delegate_task` (or review yourself sequentially if subagents are unavailable). Give each a fresh context and the fixed point plus diff command.

**Standards reviewer prompt**: review ONLY against the Standards input. For each finding return `file:line`, severity (`S0`–`S3`), the violated standard or smell, and a concrete fix. Do not report spec gaps.

**Spec reviewer prompt**: review ONLY against the Spec input. Compare the diff to the original requirements and report missing, partial, or out-of-scope behavior. Do not report style smells.

## 4. Smell Baseline

When no repo standards doc exists, use these smells from the upstream review skill:

1. Mysterious Name
2. Duplicated Code
3. Feature Envy
4. Data Clumps
5. Primitive Obsession
6. Repeated Switches
7. Shotgun Surgery
8. Divergent Change
9. Speculative Generality
10. Message Chains
11. Middle Man
12. Refused Bequest

Treat each finding as a candidate to refactor, not an automatic fix. Prefer deleting a pass-through over adding an abstraction.

## 5. Aggregate Separately

Report:

- **Standards findings** with counts by severity;
- **Spec findings** with counts by severity;
- **Verdict per axis** (pass / fail) and overall recommendation.

Do not silently drop findings. If a finding is wrong or out of scope, say why. Fix blockers first, then re-run both axes.

## Hermes Team Integration

In this workspace the final gate is the code inspector (`@coding`) and requires `[REVIEW-PASS]`. Use this skill for **self-review before handoff**, then hand the exact diff to the inspector. Do not treat a self-review as a substitute for `[REVIEW-PASS]`.

## Healthy Tension

The Stands reviewer and Spec reviewer can disagree. Keep both findings visible and let the implementer (or Hermes) decide with the user. Never collapse the two axes into one vague "looks good".
