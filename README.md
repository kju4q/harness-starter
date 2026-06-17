# Harness Starter

This is a working harness. Not a worksheet, an actual one you can open in Claude Code right now and ask questions of.

It's the simplest version of the system: one map, one identity file, and one domain (content) with real example files inside. Open it, ask it things, watch how it loads the right files to answer. Then replace the example content with your own and it becomes yours.

## What's here

- `CLAUDE.md` — the map. Tells Claude what lives where so it loads the right context every turn. This is the harness.
- `me.md` — who the person is and how they work. Loaded every time.
- `content/` — a real example domain: ideas, and what performed.
- `logs/` — a real example of weekly working notes.

## Try it (before you change anything)

1. Open this folder in Claude Code.
2. Ask: "what should I post this week based on what's been working?"
3. Watch it read CLAUDE.md, figure out that content/ and logs/ are relevant, load them, and answer from the actual files. Nothing is remembered. Everything is re-read.

That's the harness working. The answer is good because the files are good and the map told it where to look.

## Make it yours

1. Rewrite `me.md` as actually you.
2. Replace the `content/` files with your real domain (or rename it: clients/, studies/, whatever your one thing is).
3. Update `CLAUDE.md` so the map matches your folders.

Keep it to one domain at first. One folder, one domain, one map. Add more once this feels natural.
