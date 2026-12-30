---
name: writing-for-agents
description: "Write skills and agent docs with sharp pointers, less prose."
version: 1.0.0
author: Hermes Agent (adapted from Matt Pocock's writing-for-agents skill)
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [documentation, skills, authoring, agent-docs, clarity]
    related_skills: [grill-me, codebase-design]
    upstream: https://github.com/mattpocock/skills
---

# Writing For Agents

Use when writing or editing a skill, agent guide, README, or any document whose reader is an AI agent.

Agent-facing docs are **prompts and reference material**, not blog posts. Optimize for a reader who has no prior context and will follow instructions literally.

## When to Use

- Creating or editing a Hermes skill;
- Writing `AGENTS.md`, contribution docs, or runbooks for agents;
- Converting a long explanation into an actionable checklist.

## Rules

1. **One skill, one job.** A skill should cover a single repeatable workflow or decision rule. Split unrelated advice into another skill.
2. **Frontmatter is the API.** `name` is lowercase-hyphenated; `description` states the trigger and the behavior in under 60 characters. Make the trigger concrete.
3. **Progressive disclosure.** Put the short workflow in `SKILL.md`; put long examples, templates, or dense reference material in `references/` and point to them.
4. **Pointers, not summaries.** Link to the source document or reference file instead of restating it. Agents need the pointer to survive updates.
5. **Start with the trigger.** State when to use the skill and when not to. Put explicit steps before rationale.
6. **Use precise verbs and nouns.** Avoid vague words like "handle", "appropriate", "robust", or "improve". Say the exact check or action.
7. **Define terms once.** If a term has a specific meaning in this repo, define it at first use and keep it consistent.
8. **Check in-repo docs first.** If the repo already documents a workflow, reference it rather than creating a competing parallel version.
9. **Prefer examples and commands.** A 3-line diff or exact command beats a paragraph of advice.
10. **Keep it scannable.** Short sections, numbered steps, checklists, and tables only where they save reading time.

## Validation

Before finishing:

- Does every section have a clear action or fact?
- Could a fresh agent follow it without reading the conversation?
- Are file paths, commands, and names exact and current?
- Did you remove duplicated content or point to its canonical source?

## Hermes Notes

- Use `skill_manage(action="create"|"patch")` so skills sync through Hermes' skill pipeline.
- Names and descriptions appear in the skill index; keep descriptions compact and trigger-focused.
- After editing a skill, confirm it with `skill_view` and check for lint warnings.
