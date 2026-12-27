---
name: pr
description: Use for every PR. Sets naming, summary, issue, and attribution conventions.
---

Match repo naming; otherwise branch `type/short-topic`, title `type: summary`.

- Follow the repo PR template (`.github/pull_request_template.md`) if present. Brief: what, why, non-obvious risks; no diff narration.
- `Fixes #123` if resolved, else `Refs #123`; never invent either.
- Assign current user (`@me`): `--assignee @me` on creation, `gh pr edit --add-assignee @me` if already created.
- Omit CI-shown commands/results; include only manual checks or gaps.
- Before uploading screenshots or videos, read [GitHub media uploads](references/github-uploads.md).
- End with `Prepared with <agent name> (<model name>).`
