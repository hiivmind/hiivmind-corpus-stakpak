---
description: Ask questions about Stakpak documentation
argument-hint: Your question (e.g., "how does X work?", "API reference for Y")
allowed-tools: ["Read", "Grep", "Glob", "WebFetch", "AskUserQuestion", "Task", "TodoWrite"]
---

# Stakpak Corpus Navigator

Direct access to Stakpak documentation.

**User request:** $ARGUMENTS

**Corpus location:** `${CLAUDE_PLUGIN_ROOT}`

---

## If No Arguments Provided

Show a brief help message:

```
Stakpak Corpus - ask me anything!

Examples:
  /hiivmind-corpus-stakpak:navigate how does X work?
  /hiivmind-corpus-stakpak:navigate API reference for Y

For maintenance, use the corpus gateway:
  /hiivmind-corpus:hiivmind-corpus refresh stakpak
  /hiivmind-corpus:hiivmind-corpus enhance stakpak [topic]
```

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
- **Domain terms**: Technical concepts that might appear in docs (e.g., "tag" → also try "label", "field")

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
   - Offer next steps:
     - `/hiivmind-corpus:hiivmind-corpus enhance stakpak {topic}` - Add depth to a specific topic area
     - `/hiivmind-corpus:hiivmind-corpus add-source stakpak` - Add another documentation source
     - `/hiivmind-corpus:hiivmind-corpus refresh stakpak` - Check if upstream docs have new content

---

## Path Format

Index entries use the format: `{source_id}:{relative_path}`

Examples:
- `stakpak-docs:reference/api.md` - Web source
- `local:team-standards/guidelines.md` - Local uploads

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

For corpus maintenance, use the corpus gateway:

```
/hiivmind-corpus:hiivmind-corpus refresh stakpak     - Update index from upstream
/hiivmind-corpus:hiivmind-corpus enhance stakpak X   - Add depth to topic X
/hiivmind-corpus:hiivmind-corpus status stakpak      - Check corpus freshness
```
