---
name: hiivmind-corpus-stakpak-navigate
description: This skill answers questions about Stakpak documentation. Use when user asks about stakpak, infrastructure, iac, platform. Triggers: stakpak, infrastructure, iac, platform.
---

# Stakpak Documentation Navigator

Direct access to Stakpak documentation.

**User request:** $ARGUMENTS

**Corpus location:** `${CLAUDE_PLUGIN_ROOT}`

---

## Navigation Process

1. **Search the indexes first** (see Index Search section below)
   - Extract key concepts from the question
   - Grep the indexes for those terms
   - If matches found → use those entries directly
2. **If no search matches, navigate by section**:
   - Read the index: `data/index.md`
   - Check for tiered index (if main index links to sub-indexes like `→ See [index-actions.md]`)
   - Find relevant section and read sub-index if tiered
3. **Parse path format**: `{source_id}:{relative_path}`
4. **Check for `⚡ GREP` marker** - if present, use Grep instead of Read (see Large Structured Files section)
5. **Look up source** in `data/config.yaml` by ID
6. **Get content** based on source type (see Source Access below)
7. **Answer** with citation to source and file path

---

## Index Search (Recommended First Step)

**Before reading sections sequentially, SEARCH the indexes for relevant terms.**

### Step 1: Extract Key Concepts

Analyze the user's question and extract:
- **Explicit terms**: Words directly used in the question
- **Synonyms**: Related terms (e.g., "filter" → also try "view", "query", "search")
- **Domain terms**: Technical concepts that might appear in docs

### Step 2: Search All Index Files

```bash
# Search for each term across all index files
grep -ri "{term}" data/ --include="*.md"
```

**Tip:** Search for the most specific term first. If no matches, broaden to synonyms.

### Step 2b: Search Entry Keywords (High Priority)

Index entries may have keyword lines for operational lookup:

```markdown
- **Entry Title** `source:path.md` - Description
  Keywords: `keyword1`, `keyword2`, `keyword3`
```

**Keyword matches are high-confidence** - if a user asks about a term and an entry has matching keywords, that's a direct hit.

### Step 3: Use Search Results (Priority Order)

If grep finds matches, prioritize in this order:

1. **Keyword match** (highest confidence): Entry has `Keywords:` line matching the search term → use that path immediately
2. **Direct description hit**: Entry description directly matches the question → use that path
3. **Related hit**: Entry is in the right area but doesn't directly answer → **GO TO STEP 4 IMMEDIATELY**
4. **No hit in index**: The topic may not be indexed → **GO TO STEP 4 IMMEDIATELY**

**CRITICAL: Use the EXACT path from the index! NEVER guess or invent filenames.**

### Step 4: Clarify Before Exploring (IMPORTANT!)

**STOP HERE if you only found related content, not a direct answer.**

Don't start exploring, guessing paths, or searching the source files. Instead, **use AskUserQuestion** to clarify:

**Present these options:**

1. **Clarify the request** - Maybe the question can be rephrased
   - "Could you rephrase your question? I searched for '{terms}' but found no matches."
   - Suggest alternative terms: "Did you mean '{synonym}' or '{related_term}'?"

2. **Show what's available** - Help the user find related content
   - "The closest sections I found are: {list nearby sections}"
   - "Would any of these help: {list related entries}?"

3. **Identify an index gap** - If the user confirms their request was valid
   - "This topic isn't covered in the current index."
   - Offer: "Would you like me to enhance the index for this topic?"

---

## Tiered Index Navigation

Large corpora may use **tiered indexes** with a main index linking to detailed sub-indexes:

```
data/
├── index.md              # Main index with section summaries
├── sections/             # Detailed sub-indexes
│   ├── section-a.md
│   └── section-b.md
```

**How to navigate:**

1. **Start with main index** (`data/index.md`)
2. **Identify the relevant section** from user's question
3. **If section links to sub-index**: Read that sub-index for detailed entries
4. **Quick Reference entries** in main index have direct paths - use those for common lookups

---

## Path Format

Index entries use the format: `{source_id}:{relative_path}`

Examples:
- `stakpak-docs:get-started/install-stakpak` - Installation guide
- `stakpak-docs:how-it-works/rulebooks` - Rulebooks documentation
- `stakpak-api:/v1/agents/sessions` - Agent sessions API endpoint

---

## Source Access

### For web sources (GitBook)

**Step 1 - Check for cached content:**
Look in `.cache/web/{source_id}/` for cached pages.

**Step 2a - If cache exists:**
Read from `.cache/web/{source_id}/{cached_file}` using the Read tool.

**Step 2b - If cache miss (fallback):**
Fetch from the web URL. For GitBook sources:
```
https://stakpak.gitbook.io/docs/{relative_path}
```

Use WebFetch to retrieve content.

### For local sources

Read directly from: `data/uploads/{source_id}/{path}`

---

## Large Structured Files (schemas, specs, configs)

For large files like GraphQL schemas, OpenAPI specs, or JSON configs, **DO NOT read the entire file**. Use Grep to search precisely:

```bash
# Find a type definition
grep -n "^type {Name} " schema.graphql -A 30

# Find an endpoint
grep -n "/{path}" openapi.yaml -A 30
```

**When to use Grep vs Read:**
- File > 1000 lines → prefer Grep
- Looking for specific definition → Grep with `-A` context
- Need surrounding context → Grep with `-B` and `-A`

---

## File Locations

- **Index**: `data/index.md` (and `data/sections/*.md` if tiered)
- **Config**: `data/config.yaml` (has sources array with per-source tracking)
- **Web cache**: `.cache/web/{source_id}/` (fetched web content, gitignored)
- **Local sources**: `data/uploads/{source_id}/` (user-uploaded files)

---

## Output

- Cite the source ID and file path for reference
- Include code examples from the docs
- Suggest related docs from the same index section
- Note source type and freshness warnings if relevant

---

## Corpus Maintenance

For corpus maintenance, use the parent plugin:

```
/hiivmind-corpus refresh stakpak     - Update index from upstream
/hiivmind-corpus enhance stakpak X   - Add depth to topic X
/hiivmind-corpus status stakpak      - Check corpus freshness
```

---

## Making Projects Aware of This Corpus

If you're working in a project that uses Stakpak but doesn't know about this corpus, you can add awareness to the project's CLAUDE.md.

**The `references/project-awareness.md` file** contains a ready-to-use snippet that can be added to any project's CLAUDE.md.

### When to Suggest Injection

Suggest adding project awareness when:
- User is working in a project that heavily uses Stakpak
- User repeatedly asks Stakpak questions without invoking the corpus
- User says "I keep forgetting to use the docs"

---

## Example Sessions

### Documentation Question

**User:** "how do I use feature X?"

1. Grep `data/` for "feature X"
2. Find entry like `stakpak-docs:guides/feature-x.md`
3. Fetch from web or read from cache
4. Answer with code examples and link to source
