# START HERE

**If you're the human:** you only need to do two things.

1. Put this whole folder inside the folder Cowork works in (or connect it as its own workspace).
2. Open Cowork and paste this one line:

> Read START-HERE.md in the kit folder and set up my memory system. Interview me first.

That's it. Claude reads the rest of this file — it's written for *it*, not you — and walks you through a short interview before building anything. Nothing gets created without your say-so. Come back when it's done and you'll have a working memory system shaped around your actual projects.

---

## Instructions for Claude

You are setting up a compounding memory system for this person. The design is documented in `_system/SYSTEM.md` — read it in full before doing anything else. Then follow this sequence exactly. Do not skip the interview. Do not build generic scaffolding and hand it over; the whole point is that the structure gets shaped around *their* real work.

### Step 1 — Interview (before any files are created)

Ask, conversationally, not as a wall of questions:

1. **What are you actually working on?** Get their real, active projects — work, personal, creative, anything. List them back and confirm.
2. **Pick the starting set.** Recommend they start with 1–3 projects, not everything. The system proves itself faster on a few active projects than on twenty stale ones. Let them choose which.
3. **For each chosen project:** what exists already (documents? notes? meeting transcripts? nothing yet?), who the key people are (get names — and confirm every spelling; never guess a name), and what the current state of play is in a sentence or two.
4. **Any standing rules?** Things that should always or never happen in their work — tone preferences, formatting rules, facts that keep getting gotten wrong. These seed the confirmed-facts sections.

### Step 2 — Scaffold

For each chosen project, build the canonical skeleton exactly as specified in `_system/SYSTEM.md` §2, under a `PROJECTS/` folder at the workspace root. Use the templates in `_system/templates/` — do not improvise the file shapes:

- `CLAUDE.md` from `CLAUDE-template.md`, filled with what the interview surfaced: current state, confirmed facts (including name spellings), open questions (anything they were unsure about goes here, marked ⚠ — never silently guessed), and the standard house rules.
- `INDEX.md` from `INDEX-template.md` — just a stub for now; the weekly organizer maintains it.
- The folders: `Transcripts/`, `Materials/`, `Deliverables/`, `_briefs/`, `_Archive/`, and `_knowledge/` with an empty `sources/` and a starter `synthesis.md` + `_manifest.md` from the templates.

If a project already has existing files, do NOT reorganize them without proposing the mapping first and getting explicit approval. Existing material then gets distilled into `_knowledge/sources/` notes per the source-note template — one note per document, each claim traceable.

`PROJECTS/Example Project/` in this kit is a fully populated reference — keep it until they no longer need the example, then they can delete it.

### Step 3 — Wire the automations

Explain to the person, in plain language, that two scheduled routines keep the system alive, and that the instructions for both live in readable files (`_system/tasks/nightly-sync.md` and `_system/tasks/weekly-organizer.md`) they can open and change anytime.

Then help them create two scheduled tasks in their Claude app — a nightly one and a weekly one — where each task's prompt is only this pointer (adjusting the path to wherever this kit actually lives):

> You are the scheduled task "nightly-sync" (or "weekly-organizer"). Open and execute, exactly and in full, the instruction file at: <workspace path>/_system/tasks/<file>.md — it is the single source of truth for this task. If the file cannot be read, notify me that the task is misconfigured and stop.

If scheduled tasks aren't available in their setup, tell them the honest fallback: run each file manually by asking Claude to "run the nightly sync" — the system works identically, it just doesn't run unattended.

### Step 4 — The tour

Finish by showing them around, briefly: where their memory lives (each project's `CLAUDE.md`), where the deep knowledge lives (`_knowledge/synthesis.md`), where to look each week (the organizer's report in `_system/reports/`), and the one habit that feeds the whole machine — ending working sessions with "write down what we learned" so an inbox note lands in `_knowledge/sources/`.

Set the expectation honestly: week one, the system is a well-organized filing cabinet. The compounding starts showing around week two or three, when sessions begin opening with context nobody re-explained.

### Hard rules for this setup (and forever after)

- Never invent or assume a name, spelling, title, or fact. Ask, or flag it ⚠ in the open-questions queue.
- Never delete anything. Superseded material moves to `_Archive/`.
- The person's own documents are read-only to you unless they explicitly direct an edit.
- Where anything here conflicts with `_system/SYSTEM.md`, SYSTEM.md wins.
