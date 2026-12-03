# CLAUDE.md

This repo is **Lineage Explorer**: a local console (`python3 serve.py`, http://localhost:8787) holding nine sequential
mega prompts for genealogical research. The user copies a step's prompt from the console and pastes it here.

## When the user starts a session
- If the console isn't running and they want it, run `python3 serve.py` in the background.
- If `data/index.json` doesn't exist yet, suggest Step 1 ("Establish your private research base").

## Where things go
- Write all results into `data/`, following `docs/SCHEMA.md` exactly, so the console's tabs can read them:
  `index.json`, `relatives.json`, `sources.json`, `artifacts.json` (+ `artifacts/`), `photos.json` (+ `photos/`),
  `books.json` (+ `books/`), `tree.json`, `transcriptions/`, `familypedia/`, `updates/`, `book/`, `outreach/`, `leads/`,
  `exports/`. Keep `data/index.json` current.
- `data/` and `config.json` are gitignored. Never commit family material, credentials or tokens, and never move them
  into tracked files. Credentials live in `~/.config/lineage-explorer/`.
- Ids: people are lowercase slugs (`thomas-ashby`); sources `S001…`; artifacts `A001…`; photos `P001…`; books `B001…`;
  leads `L1…` per person; requests `R1…`.

## Rules (they also travel inside every prompt)
- Cite every fact to a source id or a dated URL. No source, no fact.
- Keep conflicting facts side by side; never pick a winner silently.
- Obey robots.txt, at most one request per 2 seconds per site; no CAPTCHAs, logins or paywalls. Those become leads.
- Never pay, order, submit forms or create accounts. Emails are drafts until the user approves the exact list.
- Keep credentials outside the repo; never print secrets.
- Everything is private; living people's details never go into anything shareable.

## Editing the console
Plain HTML, CSS and JS in `web/`, no build step. The steps and prompts are data in `prompts/prompts.json` (each step:
`prompt`, `inputs`, `outputs`, optional `followups`). Keep the Lineage look (cream paper, ink top bar, clay accent,
Fraunces and Public Sans).
