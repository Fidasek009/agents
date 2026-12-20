---
name: shutup
description: Use after finishing work to prune docs, comments, PRs, and agent instructions.
---

Aggressively cut any text that doesn't deserve its place.

## Any .md file

Keep only durable info, still true in a month. Every word must earn its place and fit its surroundings. Text that doesn't fit is a warning sign: cut or rewrite it.

Cut:
- volatile or versioned facts
- duplicated info
- anything defined in code/config: name the source, don't repeat it
- overlong descriptions

## AGENTS.md and SKILL.md

Any information that takes no effort to figure out for you should get removed. Agents aren't stupid. Agent guidance belongs in AGENTS.md, not README.

## PR and Issue and similar user-facing text

Never bury the reader in a wall of text; they won't read it. Prefer visuals (e.g. Mermaid) over text. Short sentences, short paragraphs, bullets, tables. Lead with what the reader came for.

## Comments and docstrings in code

CODE SHOULD BE SELF-EXPLANATORY! A comment signals unclear code, refactor it instead. Comments/docstrings: explain WHY only, never WHAT.
