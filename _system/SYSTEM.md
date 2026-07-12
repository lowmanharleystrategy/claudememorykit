# SYSTEM.md — the constitution

This file governs how the whole workspace behaves. Every automated routine reads it before acting; every working session should too. When any other instruction conflicts with this file, this file wins. To change how the system behaves, change this file.

## 1. The core rule: derived, never authored

Every project contains two kinds of files, and they never blur:

**The record (human layer).** Transcripts, received documents, finished work, the person's own notes. Things that happened. This layer is the source of truth and is READ-ONLY to the AI — never edited, never reorganized without explicit approval.

**The interpretation (derived layer).** The `_knowledge/` folder: distilled notes, the synthesis, the manifest. Maintained by the AI, and derived one-way from the record. Every claim in the derived layer carries a `[src: ...]` tag pointing at the source file it came from.

If interpretation and record ever disagree, the record wins and the interpretation gets rebuilt. There is no path by which the AI's beliefs may detach from the evidence.

## 2. The canonical skeleton

Every project, no exceptions:

```
PROJECTS/<Name>/
├── CLAUDE.md          ← operating memory: read FIRST, every session
├── INDEX.md           ← file catalog, maintained by the weekly organizer
├── Transcripts/       ← one file per meeting/call: YYYY-MM-DD_<topic>.md
├── Materials/         ← inputs from the outside world
├── Deliverables/      ← finished work
├── _briefs/           ← automation-generated prep documents
├── _knowledge/        ← the derived layer
│   ├── synthesis.md   ← everything known, by theme, source-tagged
│   ├── sources/       ← one distilled note per input; inbox_*.md notes land here
│   └── _manifest.md   ← log of what has been processed, when
└── _Archive/          ← superseded versions + _rename-ledger.md logging every move
```

Consistency is the point: a session that has never seen a project already knows where everything is.

## 3. Reading order

A ladder — start at the top, descend only as needed:
`CLAUDE.md` → `_knowledge/synthesis.md` → `_knowledge/sources/` → raw files.
Quick questions never leave the top rung.

## 4. Operating memory rules (CLAUDE.md)

- Hard cap: ~8KB (about a page and a half). Memory nobody can skim is memory nobody uses.
- Maintained by REWRITING, never appending. Each nightly sync recomposes it as a current snapshot, keeps at most the two most recent dated updates inline, and rolls older history into synthesis.md.
- Constitutionally protected from compaction: confirmed decisions, checked facts and name spellings, the open-questions queue, and anything marked sensitive.

## 5. Write-back (how sessions feed the system)

Any session that learns something durable — a decision, a correction, a reaction, a changed plan — writes a small dated note before it ends:
`_knowledge/sources/inbox_<origin>_YYYY-MM-DD_<slug>.md` (see the template).
The nightly sync integrates these and stamps them `Integrated: <date>`. Notes are never deleted after integration; they are the paper trail.

## 6. Flag, never guess

The AI never resolves an ambiguity on its own. Uncertain names, conflicting sources, possibly-stale decisions: written into the ⚠ open-questions queue in the project's CLAUDE.md, where they wait for a human ruling. The weekly organizer rolls all queues into one report for a single weekly triage.

## 7. Naming and hygiene

- Dated files: `YYYY-MM-DD` prefixes for transcripts and notes; deliverables carry date + project + version.
- Nothing is ever deleted. Superseded → `_Archive/`, and every move is recorded in `_Archive/_rename-ledger.md`.
- Nothing gets written to the workspace root. Outputs route to the project they belong to; automation reports route to `_system/reports/`.

## 8. Automation governance

The scheduled tasks' real instructions live in `_system/tasks/*.md` — versioned, readable, editable. The prompt inside the scheduling app is only a three-line pointer to the file. Change behavior by editing files, never by editing the app.

## 9. Health metrics (reported weekly by the organizer)

Stray files at workspace root (target: 0) · projects missing their `_knowledge/` layer (target: 0) · CLAUDE.md files over the size cap (target: 0) · automations completing on schedule · open flags closed vs. opened, trending down.
