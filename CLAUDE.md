# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a **hiivmind-corpus documentation corpus** for Stakpak. It was created by the `hiivmind-corpus` meta-plugin and provides always-current access to Stakpak documentation with intelligent navigation.

## IMPORTANT: Maintenance Skills

This corpus is managed by the **hiivmind-corpus** plugin system. **Do not manually edit** `data/index.md` or `data/config.yaml` - use these skills instead:

| Skill | Purpose | When to Use |
|-------|---------|-------------|
| `hiivmind-corpus-add-source` | Add new documentation sources | Adding git repos, web pages, or local files |
| `hiivmind-corpus-build` | Build/rebuild the documentation index | After init, or for full rebuilds |
| `hiivmind-corpus-enhance` | Deepen coverage on specific topics | When more detail is needed on a topic |
| `hiivmind-corpus-refresh` | Update index from upstream changes | When source docs have been updated |

### Example Usage

```
# Add a new source
"Add the stakpak examples repo as a source"

# Build or rebuild the index
"Build the Stakpak documentation index"

# Enhance a topic
"Enhance the index with more detail on authentication"

# Refresh from upstream
"Refresh the Stakpak corpus from upstream"
```

## Directory Structure

```
hiivmind-corpus-stakpak/
├── .claude-plugin/
│   └── plugin.json               # Plugin manifest
├── skills/
│   └── navigate/
│       └── SKILL.md              # Navigation skill (auto-invoked for Stakpak questions)
├── commands/
│   └── navigate.md               # User-invocable navigate command
├── data/
│   ├── config.yaml               # Source definitions and tracking (managed by skills)
│   ├── index.md                  # Documentation index (managed by skills)
│   └── uploads/                  # Local document uploads
├── references/
│   └── project-awareness.md      # CLAUDE.md snippet for projects using Stakpak
├── .cache/                       # Cached web content (gitignored)
├── .gitignore
└── README.md
```

## Key Files

| File | Purpose | Editable? |
|------|---------|-----------|
| `data/config.yaml` | Source definitions, tracking | **No** - use `hiivmind-corpus-add-source` |
| `data/index.md` | Documentation index with summaries | **No** - use `hiivmind-corpus-build/enhance/refresh` |
| `skills/navigate/SKILL.md` | Navigation skill instructions | Yes, for customization |
| `.claude-plugin/plugin.json` | Plugin metadata | Yes, for metadata updates |

## How Navigation Works

When you ask questions about Stakpak, the navigate skill:

1. Reads `data/index.md` to find relevant file paths
2. Fetches content from `.cache/web/{source_id}/` (cached) or GitBook URL (remote)
3. Cites sources and suggests related documentation

## Source Types

This corpus uses web sources:

- **web**: Cached pages in `.cache/web/{source_id}/` - fetched from GitBook
- **local**: Uploaded files in `data/uploads/{source_id}/` - use `hiivmind-corpus-add-source` to add

## Requirements

- `hiivmind-corpus` plugin must be installed (provides maintenance skills)
