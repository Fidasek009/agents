---
name: shutup
description: Use after you finish any kind of work. Helps to make AI shut up.
---

Agressively cut any text that doesn't deserve it's place.

## Any .md file

All documentation files need to contain DURABLE information that will be relevant in a month same as it is now. Every word in the file needs to have a reason for being there and it needs to earn it's place.

Cut:
- versions of something that gets updated reguraly
- any form of info duplication
- excessive description of something that does not deserve the space it takes up in the file.

## AGENTS.md and SKILL.md

Any information that takes no effort to figure out for you should get removed. Agents aren't stupid and they can figure things on their own. Agent guidance belongs into AGENTS.md and NOT into README.

## PR and Issue and similar user-facing text

Never waste time and attention of a human by presenting him with a wall of text, he will not read it. Prefer visual description (e.g. mermaid) over text. Use short clear sentences, short paragraphs, bullet points, tables. The first thing the user should see is what he expects to see there.

## Comments and docstrings in code

CODE SHOULD BE SELF-EXPLANATORY! Any comment or docstring in the code is a warning sign that it is not written according to clean code principles. Refactor the code to make sense rather than leaving comments around. Comments and docstrings can only explain the WHY and never the what.
