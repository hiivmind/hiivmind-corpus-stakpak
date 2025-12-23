# Stakpak Documentation Corpus

A Claude Code plugin providing always-current access to Stakpak documentation with intelligent navigation.

## Features

- **Indexed Navigation**: Structured index of all Stakpak documentation with summaries, key concepts, and cross-references
- **Automatic Updates**: Incremental index updates from upstream documentation changes
- **Smart Matching**: Finds relevant docs based on concepts, summaries, and section headings

## Installation

### As a Plugin

```bash
# Add the marketplace containing this plugin
/plugin marketplace add hiivmind/hiivmind-corpus-stakpak

# Install the plugin
/plugin install hiivmind-corpus-stakpak

# Restart Claude Code
```

### Manual Installation

Clone this repository to your Claude Code plugins directory.

## First-Time Setup

After installing, use the `hiivmind-corpus-build` skill to build the index:

```
Please build the Stakpak documentation index
```

This requires the `hiivmind-corpus` meta-plugin to be installed.

## Maintenance Skills

This corpus is managed by **hiivmind-corpus** skills:

| Skill | Purpose |
|-------|---------|
| `hiivmind-corpus-add-source` | Add new documentation sources |
| `hiivmind-corpus-build` | Build/rebuild the documentation index |
| `hiivmind-corpus-enhance` | Deepen coverage on specific topics |
| `hiivmind-corpus-refresh` | Update index from upstream changes |

## Usage

### Automatic Navigation

The navigation skill is model-invoked. Simply ask questions about Stakpak:

```
How do I configure Stakpak for my project?
What are the available Stakpak integrations?
How does Stakpak handle infrastructure state?
```

Claude will automatically find and cite relevant documentation.

### Index Updates

Refresh from upstream changes (uses `hiivmind-corpus-refresh`):

```
Refresh the Stakpak corpus from upstream
```

Full rebuild (uses `hiivmind-corpus-build`):

```
Rebuild the Stakpak documentation index from scratch
```

Enhance a specific topic (uses `hiivmind-corpus-enhance`):

```
Add more detail about authentication to the Stakpak index
```

## Skills

### hiivmind-corpus-stakpak-navigate

Finds relevant documentation for Stakpak-related coding tasks. Automatically invoked when you ask about:

- Infrastructure as Code patterns
- Platform configuration
- API reference
- Getting started guides

## File Structure

```
hiivmind-corpus-stakpak/
├── .claude-plugin/
│   └── plugin.json           # Plugin manifest
├── skills/
│   └── navigate/
│       └── SKILL.md          # Documentation navigation
├── commands/
│   └── navigate.md           # User-invocable command
├── data/
│   ├── config.yaml           # Source config + settings
│   └── index.md              # Generated documentation index
├── .cache/                   # Cached web content (gitignored)
└── README.md
```

## Configuration

The `data/config.yaml` and `data/index.md` files are managed by hiivmind-corpus skills. Do not edit them manually.

To add new sources, use `hiivmind-corpus-add-source`. To rebuild or enhance the index, use `hiivmind-corpus-build` or `hiivmind-corpus-enhance`.

## Requirements

- `hiivmind-corpus` meta-plugin installed (provides maintenance skills)
- Claude Code with plugin support

## License

MIT
