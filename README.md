# Local Content Context Skill

English | [中文](README.zh.md)

Use this skill when an agent should read a local content knowledge base before
writing, planning, summarizing, scripting, or selecting media.

The skill is intentionally domain-neutral. It can support nonprofits,
community programs, schools, studios, creator archives, local businesses, or any
recurring project with a curated knowledge layer.

## Skill

- `local-content-context`

## What It Helps With

- Load approved names, project facts, privacy rules, and channel guidance.
- Treat historical examples as references, not current facts.
- Avoid inventing dates, quotes, counts, outcomes, partner roles, or activity details.
- Read only task-relevant local files and avoid unrelated sensitive material.
- Hand off to task-specific skills after shared context is loaded.

## Expected Local Knowledge Layout

```text
content-knowledge/README.md
content-knowledge/01-organization-and-programs/
content-knowledge/02-content-rules/
content-knowledge/03-channel-rules/
content-knowledge/04-visual-rules/
```

Configure the local archive root as needed:

```bash
export CONTENT_ARCHIVE_ROOT=/absolute/path/to/local-content-archive
export KNOWLEDGE_ROOT="$CONTENT_ARCHIVE_ROOT/content-knowledge"
```

## Install

After publishing this repository:

```bash
npx skills add ymzhang10/local-content-context-skill
```

Manual Codex install:

```bash
git clone https://github.com/ymzhang10/local-content-context-skill.git
mkdir -p "$HOME/.codex/skills"
cp -R local-content-context-skill/skills/* "$HOME/.codex/skills/"
```

## Validate

```bash
./scripts/validate.sh
```

## Safety

Do not commit local archives, source forms, photos, spreadsheets, credentials,
generated outputs, or private facts into this repository.
