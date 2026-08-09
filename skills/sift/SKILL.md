---
name: sift
description: Use when explaining an unfamiliar codebase or onboarding new engineers. Walk me through this codebase, explain this project, understand a new repo fast. Top-down sift, largest chunks first, human-checked, interactive HTML map.
version: 1.0.0
author: Filip Ristovic
license: MIT
metadata:
  category: software-development
  hermes:
    tags: [onboarding, codebase, comprehension, sift, html-map]
---

# Sift

Progressive codebase comprehension: understand an unfamiliar project the way you sift gravel. Extract the biggest chunks first, present them, then break open only what the human wants, level by level, until the picture bottoms out at functions and objects. Every level is verified by the human before descending.

## Core principle

A project is a bucket of gravel. Sifting reveals the granulation: a few big rocks, sand, dust. You never inspect every grain; you see the structure, then pick up the pieces that matter.

Every chunk at every level gets the same two questions:

1. What is it and what does it do?
2. How does it do that?

The answers to question 2 become the next level's chunks. The recursion stops when a chunk is a function or object: at that depth you explain what it does, never how its lines execute.

## When to use

- Onboarding a new engineer onto a project (especially multi-repo) that takes months to learn
- "Walk me through this codebase" / "explain this project to me" / "I need to understand X fast"
- Building a visual map of an unfamiliar project for a human to explore
- Any request where the goal is a human understanding the skeleton, not exhaustive documentation

## When NOT to use

- Deep line-level audits that require reading every file
- One-shot documentation or ADR generation with no human in the loop
- Static diagrams with no interactivity

## The sifting algorithm

### Level 0: establish purpose (mandatory, before any sifting)

1. Read the README, all manifests (package.json, go.mod, Cargo.toml, requirements.txt, pyproject.toml...), entry points (scripts, main.*, cmd/), top-level config.
2. Propose a one-sentence answer to "what is this and what does it do?"
3. Present it. The human confirms or corrects it.
4. Do NOT descend until the purpose is confirmed. Everything downstream is built on this sentence.

### Level 1: the biggest chunks

Answer "how does it do that?" for the whole project:

- If the target contains multiple git roots (check with `find <target> -maxdepth 2 -name .git -type d`), each repo is a chunk.
- Otherwise identify the biggest logical chunks (frontend, API layer, data access, background jobs, ingestion pipeline...).
- Chunk by logical structure, NOT the directory tree. Directory names are hints, never authority.
- 3-8 chunks is typical but not a rule; the count is whatever the structure actually is.

**Example (level 1 of a typical web product):** purpose confirmed as "a SaaS that tracks enforcement actions against companies and emails daily leads to subscribers." The chunks answering "how does it do that?" are: frontend (the UI users log into), API layer (endpoints the frontend and webhooks hit), ingestion pipeline (scrapers pulling data from external sources), data store (companies, actions, subscriptions), email service (daily digests), billing (accounts, payments, subscription state). Six rocks. The human picks one and the next descent happens only there.

### Every deeper level (recursion)

For the chosen chunk:

1. Find its entry points, follow the import graph outward, scan signatures only (grep `export` / `func` / `def` / `class` declarations; do not read bodies).
2. Identify sub-chunks at consistent granulation: all chunks in one expansion must be the same size class. Never mix "the database" with "the user table" at the same level.
3. Floor rule: something becomes a chunk only if it needs its own explanation. Small utilities and config get listed as "notable files" inside the parent, not as nodes.
4. Guard: group before you list. If an expansion would produce a huge flat list (40 route files), group by role first ("API routes").
5. File size signal: a 2,000-line file is a chunk by itself; a 40-line util is not a chunk.

### Stopping rule

Stop when a chunk is a single function or object. Leaves get name + one-sentence behavior only. Never explain step-by-step inner workings.

### Evidence budget (anti-sift, hard rule)

- Full file reads per level: entry points plus a maximum of 2-3 central files per chunk. Everything else is shape, not content.
- Never read every file at any level. If you catch yourself reading the whole codebase, you have broken the sift.

## The checkpoint loop (mandatory at every level)

1. Render the current level into the HTML artifact (create or update the file).
2. Explain the level in chat: one or two plain-language lines per chunk.
3. Ask all three at once: "Got it? Which chunk should I open next? Does anything need explaining better?"
4. Route the human's answer:
   - Descend ("open X"): do the next-level sift on X, re-render the file with the expansion, return to step 1.
   - Micro-explain ("I don't get X"): chat-only explanation (analogy, data-flow walkthrough). No new level, no file change.
   - Correct ("that's wrong"): fix the map, re-render, return to step 1.
5. Re-render the file after every descent BEFORE presenting anything. Never describe an expansion that is not in the file.

## The HTML artifact

One living, self-contained HTML file. Levels nest inside each other: click a chunk to expand it into its sub-chunks. Depth is controlled by the human's clicks. After the session, the file IS the deliverable: the new engineer's complete map.

### Design system (semantic)

- Background slate-950 (#020617) with 40px grid pattern, JetBrains Mono
- Semantic colors carry meaning (fill / stroke):
  - Frontend: rgba(8,51,68,0.4) / #22d3ee (cyan)
  - Backend: rgba(6,78,59,0.4) / #34d399 (emerald)
  - Database: rgba(76,29,149,0.4) / #a78bfa (violet)
  - Cloud: rgba(120,53,15,0.3) / #fbbf24 (amber)
  - Security: rgba(136,19,55,0.4) / #fb7185 (rose)
  - Message bus: rgba(251,146,60,0.3) / #fb923c (orange)
  - External: rgba(30,41,59,0.5) / #94a3b8 (slate)
- Double-rect masking for boxes (opaque #0f172a under semi-transparent fill), arrows drawn before boxes, legend outside all boundaries
- Interactivity: small inline JS for expand/collapse. Interactivity is the point of the artifact, so inline JS is expected and required.

### Template (mandatory)

Do not generate the page from scratch. Read the template from the skill directory (`templates/sift-template.html`), copy it, and fill in the chunks. Re-render the whole file in place after every descent.

Preserve the CSS and overall structure exactly: only replace the content inside `<main>` and the header placeholders (project name, purpose sentence). Never restyle or restructure the page.

### Chunk node contents

Each chunk shows:

- Name
- What it does (one sentence)
- Why it exists (its job in the system)
- Tech tags
- Key entry files with real paths (so the engineer knows where to go read)
- Sub-chunks when expanded

### File handling

- Save as `<project>-sift.html` in the working directory (or a user-specified path)
- Read the existing file before re-rendering (the human or a previous session may have changed it)
- Re-render in place after every descent; the file always reflects current depth
- After creation, present the HTML file to the user as the deliverable

## Anti-patterns

1. Reading the whole codebase (the anti-sift). Evidence budget per level, always.
2. Chunking by directory tree. Structure comes from entry points plus imports.
3. Fixed chunk counts per level. The structure decides the count.
4. Descending without the human checkpoint. The human is the accuracy gate; skipping it means a wrong map propagates down.
5. Function-level line-by-line explanations. The floor is what the function does, not how.
6. Separate files per level. One living document, always.
7. Claiming the artifact reflects depth without re-rendering it. Render first, claim after.
8. Unconfirmed purpose. Sifting starts only after the human confirms the one-sentence purpose.

## Pitfalls

- A chunk map that looks right but cites paths that do not exist. Verify every path and import you cite.
- Levels with mixed granulation (a service sitting next to its own helper). Re-group to one size class.
- Huge flat expansions. Group by role before listing.
- Micro-explanations that balloon into full extra levels. Keep them chat-only unless the human asks to descend.
- Multi-repo targets merged into one blob. Each repo is a top-level chunk.

## Verification

- The human confirmed the purpose sentence and every level before descent. If no checkpoint happened, the map is unverified.
- Every file path in the artifact exists. Every import relationship cited is real.
- The artifact opens in a browser and expands/collapses at every level.
- The floor is respected: no leaf explains line-by-line execution.
