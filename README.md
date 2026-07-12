# Claude Memory Kit

**A compounding memory system for Claude's Cowork.** It turns one-off chats into a knowledge base that organizes itself and gets sharper every night — built entirely from folders and plain text files.

> **Your AI doesn't have a memory problem. You have a filing problem.**

Most people use AI like a vending machine: ask a question, get an answer, move on. Nothing accumulates. This kit fixes that. It gives Claude a place to keep what it learns and a nightly routine that files, distills, and rewrites that knowledge while you sleep — so every day it knows more than the day before, and any new chat walks in already up to speed.

📖 **Full write-up:** [Memory Is a Filesystem](#) — *(add your article link here)*

---

## How it works

Two things run the system: one consistent folder structure that every project shares, and two scheduled tasks that keep it alive.

![The folder structure](docs/diagram-1-folder-structure.png)

![The daily loop](docs/diagram-2-daily-loop.png)

---

## Install — two minutes

1. Click the green **Code → Download ZIP** above, unzip it, and drop the folder into the folder your Claude Cowork works in.
2. Open Cowork and paste this one line:

> Read START-HERE.md in the kit folder and set up my memory system. Interview me first.

That's it. Claude reads `START-HERE.md` (it's written for Claude, not for you), interviews you about your real projects, and builds the structure around your answers. Nothing gets created without your say-so.

Expect a well-organized filing cabinet in week one. The compounding shows up around week two or three — the first time a session opens already knowing things you never re-explained.

---

## What's inside

```
claude-memory-kit/
├── START-HERE.md        ← the installer; Claude reads and runs it
├── _system/
│   ├── SYSTEM.md        ← the constitution: rules every routine obeys
│   ├── tasks/           ← the two scheduled-task instruction files
│   └── templates/       ← the shape of every file the system writes
├── PROJECTS/
│   └── Example Project/  ← a fully worked example — open every drawer
└── docs/                ← the diagrams above
```

- **START-HERE.md** — the entry point. The whole install is a text file Claude executes, which is the thesis of the whole system in miniature.
- **_system/** — the machine room. The constitution, the nightly-sync and weekly-organizer instructions, and the file templates. You'll rarely open it.
- **PROJECTS/Example Project/** — a populated example (the fictional "Coastal" engagement) so you can see the memory, the synthesis, the source notes, and an integrated inbox note doing their jobs. Delete it once you're set up.

---

## The one habit that makes it work

End any working session that taught the system something with *"write down what we learned."* That drops a small note into the project, and the nightly routine does the rest. Everything else is automated. That part is yours.

---

## License

MIT — do whatever you want with it. If it's useful, a link back is appreciated but not required.
