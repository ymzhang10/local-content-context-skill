---
name: local-content-context
description: "Load and apply a local content knowledge base for cross-channel writing, reports, public-account drafts, video scripts, visual planning, and operational content. Use when Codex needs reusable project facts, approved names, privacy rules, channel style rules, visual-selection rules, or fact-checking boundaries from a local archive before producing content."
---

# Local Content Context

## Purpose

Use a local, curated knowledge layer before writing public-facing or operational
content for a recurring project, organization, school, studio, creator archive,
community program, nonprofit, or similar local knowledge base. This skill
supplies context and safety rules; it does not replace task-specific skills for
documents, spreadsheets, PDFs, videos, or platform APIs.

## Config

Set the local archive root before use:

```bash
CONTENT_ARCHIVE_ROOT="${CONTENT_ARCHIVE_ROOT:-$HOME/local-content-archive}"
KNOWLEDGE_ROOT="${KNOWLEDGE_ROOT:-$CONTENT_ARCHIVE_ROOT/content-knowledge}"
```

The expected knowledge layout can be adapted, but a useful default is:

```text
content-knowledge/README.md
content-knowledge/01-organization-and-programs/
content-knowledge/02-content-rules/
content-knowledge/03-channel-rules/
content-knowledge/04-visual-rules/
```

## Required Loading

For every content task, read the local knowledge index first:

```text
$KNOWLEDGE_ROOT/README.md
```

Then read only the files relevant to the task. Typical files include:

```text
organization profile
program or project background
fixed names and approved wording
privacy and person-description rules
fact-checking rules
channel-specific writing rules
photo and video selection rules
```

Use the archive's source index when a task needs deeper evidence from formal
project files. Do not open unrelated finance, account, identity, registration,
contact, or raw personal-data files unless the user explicitly authorizes it for
the current task.

## Working Rules

- Prefer current user-confirmed facts over historical examples.
- Treat formal final project documents as stronger evidence than draft examples.
- Treat historical articles and samples as style references, not current facts.
- Do not invent activity details, quotations, outcomes, participant counts, dates,
  locations, or partner roles.
- Describe people respectfully through observable actions, support needs,
  practice processes, and verified changes.
- Apply photo and video privacy review by default before public use.
- Never modify originals when reviewing or redacting source media.
- Select the task-specific production skill after loading this shared context.

## Short Prompts

```text
Use the local content context to write this project summary.
Use the local content context to turn these photos into a video script.
Use the local content context before preparing this public account draft.
```
