# Limits and Data Safety

Read this before trusting the brain on an important decision. A tidy set of notes is not the same as verified truth.

## Data safety

- Only put information into this Digital Brain that your organisation's AI policy allows with your configured model and Copilot plan.
- Do not paste confidential client data, personal sensitive data, credentials, or secrets into `inbox/`, `system/about.md`, or chat unless your environment is approved for that classification.
- If in doubt, anonymise names and sensitive details before saving notes.

## Five ways this method breaks

### 1. Error compounding
If the AI writes a subtle mistake into one page, later queries repeat it. If that answer is filed back, two pages now agree on the wrong claim.
- **Mitigation:** Run `brain-check` regularly. Only mark a page `reviewed` after you verify it. The agent may record this status with your explicit confirmation under the root `AGENTS.md` review rules. Before costly decisions, check the original file in `system/raw/`.

### 2. Hallucination does not disappear
Citations look authoritative, but a `[source: file.md]` tag only proves the AI wrote a filename next to a sentence. It can still invent a connection that neither source makes.
- **Mitigation:** Spot-check claims against `system/raw/`. Treat `source_count: 1` pages as a single viewpoint.

### 3. Context ceiling
An index-first wiki works well up to roughly 100 pages per domain. Beyond that, the index becomes too large and retrieval quality drops.
- **Mitigation:** Keep `knowledge/index.md` entries to one line. Split unrelated domains into separate folders if a brain grows too wide.

### 4. Structural checks are not fact checks
`brain-check` finds mechanical problems (broken links, missing citations, index drift, flagged contradictions, stale projects). It shares the same blind spots as the model that wrote the pages and will not reliably catch reasoning errors.

### 5. Single-model blind spot
Every page reflects one model's reading of your sources. For high-stakes decisions, ask a second model or a colleague to challenge the reasoning against the raw sources in `system/raw/`.
