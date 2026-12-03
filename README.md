<p align="center">
  <img src="docs/images/logo.svg" width="112" height="112" alt="Lineage Explorer">
</p>

<h1 align="center">Lineage Explorer</h1>

<p align="center"><b>Use this prompt index to power up your genealogical research.</b><br>
Nine prompts, in order, on your own machine: from a pile of family papers to a researched, published family record.<br>
Fifteen Claude Code skills do the detailed work, and you can read, run and change every one.</p>

<p align="center">
  <a href="https://www.rexstjohn.com/writing/setting-up-your-personal-lineage-instance"><b>Read the walkthrough</b></a> ·
  <a href="https://www.rexstjohn.com/writing/setting-up-your-personal-lineage-instance"><b>Click through the slides</b></a> ·
  <a href="https://www.rexstjohn.com/files/lineage-instance-setup.pdf">Slides (PDF)</a> ·
  <a href="https://www.rexstjohn.com/writing/10-lessons-from-agentic-genealogy-research">The 10 lessons behind it</a> ·
  <a href="https://github.com/rexsaurus/Lineage">Lineage</a> ·
  <a href="https://lineage.rexstjohn.com">See a live instance</a>
</p>

<p align="center"><img src="docs/images/banner.jpg" alt="Lineage Explorer: nine prompts, in order, on your own machine"></p>

---

## Start in one prompt

You need [Claude Code](https://claude.com/claude-code), Python 3, and a folder (or a Google Drive folder) holding
whatever your family has: scans, photos, certificates, letters, books, notes or an old family-tree export.

Open Claude Code and paste this:

```text
Set up Lineage Explorer on my machine and open it. Run these, starting the
server in the background:

cd ~
git clone https://github.com/Verafyai/lineage-explorer
cd lineage-explorer
python3 serve.py

Then open http://localhost:8787 in my browser, read README.md and CLAUDE.md,
and walk me through Step 1, one screen at a time. (If I'd rather have my own
copy to change, fork the repo to my GitHub account first and clone my fork.)
```

Claude clones this repo, starts the console and opens it in your browser. Everything after that happens
in the browser, one step at a time.

<details>
<summary>Or set it up by hand</summary>

```bash
git clone https://github.com/Verafyai/lineage-explorer.git
cd lineage-explorer
python3 serve.py      # the console, at http://localhost:8787
claude                # in a second terminal: paste each step's prompt here
```

</details>

---

## How it works

<p align="center"><img src="docs/images/console.jpg" alt="The console: nine sequential steps with a progress bar, two done and step 3 next" width="880"></p>

The console is one page with nine steps, in order. **Each step is one large prompt.** It tells the agent what to
build, where to put it, and which rules to follow.

1. **Copy.** Press the step's button, or click the prompt itself. Your family's names are filled in for you.
2. **Paste.** Paste it into Claude Code, in this folder, and let it work.
3. **Tick.** Tick the step when Claude is done.

The files a step creates are listed under it and become links as they appear. **My Lineage ↗**, in the top bar,
opens your family's Lineage site, hosted on your own computer at `http://localhost:8787/site/`, in its own tab, as soon
as Step 9 has built it. The **Relatives**, **Sources** and
**Photos** tabs show everything found so far.

Behind the steps are **skills**: standing instructions for one job each (transcribe an interview, write a Familypedia
page, draft a request to an archive). Claude Code loads them on its own when the job comes up, and each step card shows
which skills it uses. The **Skills** tab lists them all, and the **Connections** tab shows which accounts are set up.

<p align="center"><img src="docs/images/step.jpg" alt="One step up close: its input box, its copy button, its prompt and the files it creates" width="720"></p>

---

## The nine steps

### Step 1: Establish your private research base
Connect Google Cloud Console and Google Drive. Claude walks you through each screen:
- [Create a project](https://console.cloud.google.com/projectcreate).
- [Turn on the Drive API](https://console.cloud.google.com/apis/library/drive.googleapis.com).
- Set up [the consent screen](https://console.cloud.google.com/apis/credentials/consent).
- Make [a desktop OAuth client](https://console.cloud.google.com/apis/credentials).

Claude keeps it all private. It then creates the index files every later step fills in: a data index, a relatives
index, a sources tree, and indexes for the original files, the photos and the books.
**Creates:** `data/index.json`, `relatives.json`, `sources.json`, `artifacts.json`, `photos.json`, `books.json`

### Step 2: Scan your files and extract your relatives
Claude reads every file in your folder, keeps the originals untouched and transcribes what it can. It pulls out every
relative (names, dates, places, relationships) and every source, each one cited.
**Creates:** your relatives and sources, `data/transcriptions/`

### Step 3: Build the full family tree
The full genealogy, with every link backed by a source. Links that rest only on family story are marked, and the brick
walls are named.
**Creates:** `data/tree.json`, a GEDCOM export

### Step 4: Write a Familypedia page for every relative
A Wikipedia-style article for every person, footnoted back to the sources.
**Creates:** `data/familypedia/`

### Step 5: Gather and label the photos
Every photo is gathered and de-duplicated. Each is labelled with who, where and when, and organised into albums.
**Creates:** the gallery, `data/photos/`

### Step 6: Turn on the weekly update
A family newsletter written from what changed that week. It is sent on a schedule to the relatives who subscribe.
**Creates:** `data/updates/`

### Step 7: Write the family book
A chapter per relative, written with book- and chapter-writing skills. It's assembled with plates, sources and an
index.
**Creates:** `data/book/`

### Step 8: Agentic outreach to the archives
Name a relative and an agent:
- locates every source you hold for them;
- works out which salient details are still missing: birth, marriage and death records, church, census, newspaper,
  ship and immigration, military, prison and school records, and books;
- finds the archives that hold them;
- drafts a specific request to each, and **shows you every email before anything is sent**.

If there's no Google connection yet, it first sets up a Gmail MCP server so it can draft and send from your account.
Two more prompts in this step handle what comes back:
- **Process the replies.** Downloads, archives and indexes what they sent, adds photos to the gallery, and links it
  all to the relative. If a researcher mentions another source, it starts a new agent to chase that one, after
  asking you. When the research is done, it drafts a polite thank-you.
- **Scan the inbox for any inbound research.** Finds new replies across every outreach thread. It updates every record,
  sub-record and view for each relative they touch.

**Creates:** `data/outreach/requests.json`, `data/leads/`

### Step 9: Deploy your Lineage site to Vercel, on your own domain
Claude builds your family's site, shows you a preview, then puts it on your own domain. You choose whether it's
password-protected or public. Living people and private correspondence are left out. Claude walks you through
[Vercel](https://vercel.com/signup) and your domain's DNS. This step is optional, and steps 1 to 8 never put anything
online.
**Creates:** `data/site/`, `data/deploy.json`

---

## Skills

<p align="center"><img src="docs/images/skills.jpg" alt="The Skills tab: fifteen skills, each with when to use it, the steps that use it, and Use skill, Run now, Show skill and Edit buttons" width="880"></p>

A skill is a set of instructions for one job, in `.claude/skills/<name>/SKILL.md`. They're real
[Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills): open Claude Code in this folder and it loads
them by itself, picks the right one when the job comes up, and runs one directly if you type its name, like
`/familypedia`.

| Skill | What it does |
|---|---|
| `interview-transcriber` | A recorded interview becomes a timestamped transcript, filed as a source |
| `document-ingest` | Scans and transcribes a file or folder into sources and relatives |
| `timeline-organizer` | One sourced timeline, with "when she was twelve" worked out and shown |
| `records-archives` | Which records exist for a person, which you hold, and who holds the rest |
| `published-sources` | Books, newspapers and open indexes, rights checked, pages cited |
| `archive-open-book` | Downloads open archive.org books; refuses lending-library ones |
| `photo-labeler` | Who, where and when for every photo, with albums and no duplicates |
| `familypedia` | A Wikipedia-style article per relative, every sentence footnoted |
| `chapter-dossier` | The research memory for each book chapter |
| `chapter-writer` | A chapter per relative: every fact sourced, lore labelled, bridges held for approval |
| `book-builder` | Assembles the book: order, plates, sources, index, PDF |
| `memoir-style-guide` | The voice and sourcing rules for everything written about the family |
| `agentic-outreach` | Finds what's missing and drafts a request to each archive, shown to you first |
| `inbox-ingest` | Files the replies, updates every record and drafts the thank-yous |
| `lineage-sync` | The data is the one source; rebuilds the views a change touches |

The **Skills** tab has a card for each:
- **Use skill** copies a ready-made request (with the relative's name filled in, and the ground rules if the box is
  ticked) to paste into Claude Code.
- **Run now** starts Claude Code for you, in this folder, and streams what it does under the card, with a **Stop**
  button. It needs the `claude` command installed, and runs `claude -p <the request> --permission-mode acceptEdits`, so
  it can edit files here without asking each time. One run at a time; each is logged in `data/runs/`.
- **Show skill** shows the full instructions, and **Edit** changes them in place. That edits the real `SKILL.md`, so
  Claude Code uses your version from then on. **Reset to original** puts back the version in git.
- **+ New skill** writes a new `.claude/skills/<name>/SKILL.md` from a name, a description and your instructions. It
  shows with a "your skill" pill and can be deleted.

The tab's index is [`prompts/skills.json`](prompts/skills.json).

## Connections

<p align="center"><img src="docs/images/connections.jpg" alt="The Connections tab: Google Cloud, Drive, Gmail, Google Photos, GitHub, Vercel and Claude Code, each with its status" width="880"></p>

The **Connections** tab has a card for each account a step can use: your Google Cloud Console project, Google Drive,
Gmail, Google Photos (optional; a Takeout export is fine), GitHub, Vercel and the Claude Code CLI. Each says which steps
need it, links to the exact console pages, and shows whether it's connected. **Connect** copies a prompt that walks you
through it one screen at a time; you sign in yourself. Keys and tokens are kept in `~/.config/lineage-explorer/`, never
in the repo, and the status check only looks for them (or asks `gh` and `vercel` whether you're signed in). It never
reads or shows a secret. Steps that need an account show a **Needs** chip that links here.

---

## Private by default

- Everything Claude finds goes into `data/`, which is **gitignored**, and into a Drive folder shared with no one.
- Credentials live outside the repo, in `~/.config/lineage-explorer/`.
- Every prompt can carry the same ground rules. A checkbox on the page adds them:
  - cite every fact, and keep conflicting facts side by side;
  - obey robots.txt;
  - no logins, CAPTCHAs or paywalls;
  - never pay for or submit anything;
  - send emails only after you approve them;
  - keep living people private.
- The console only answers itself. It listens on 127.0.0.1, and every change it makes (saving a prompt or a skill,
  starting a run) needs the page's own one-time token and must come from `http://localhost:8787`, so another website
  open in your browser can't use it.

## Make the prompts yours

- **Click any prompt** to copy it.
- **Edit** changes a prompt in place, on the page, and **Reset to original** undoes it.
- **+ Add your own prompt** keeps your own giga prompts with any step.

Your edits are saved on your computer in `prompts/custom.json` (gitignored). Skills are edited in place, in
`.claude/skills/` (see [Skills](#skills)). The built-in steps are data in
[`prompts/prompts.json`](prompts/prompts.json), and the file formats are in [`docs/SCHEMA.md`](docs/SCHEMA.md).

## The talk

Lineage Explorer was released for a talk at the Seattle Genealogical Society's AI for Genealogy SIG on
3 December 2026.

<p align="center">
  <a href="https://www.rexstjohn.com/writing/setting-up-your-personal-lineage-instance"><img src="https://www.rexstjohn.com/images/blog/lineage-instance/slide-01.webp" width="32%" alt="Slide 1: Set Up Your Own Lineage Instance"></a>
  <a href="https://www.rexstjohn.com/writing/setting-up-your-personal-lineage-instance"><img src="https://www.rexstjohn.com/images/blog/lineage-instance/slide-03.webp" width="32%" alt="Slide 3: Paste one prompt into Claude Code"></a>
  <a href="https://www.rexstjohn.com/writing/setting-up-your-personal-lineage-instance"><img src="https://www.rexstjohn.com/images/blog/lineage-instance/slide-07.webp" width="32%" alt="Slide 7: Steps 7 to 9"></a>
</p>

- **[Setting Up Your Personal Lineage Instance](https://www.rexstjohn.com/writing/setting-up-your-personal-lineage-instance)**:
  the walkthrough, with the click-through deck ([PDF](https://www.rexstjohn.com/files/lineage-instance-setup.pdf)).
- **[10 Lessons Learned from Agentic Genealogical Research](https://www.rexstjohn.com/writing/10-lessons-from-agentic-genealogy-research)**:
  what I learned turning a 3.5-hour interview with my dad into a 230-page book.

## Part of Lineage

Lineage Explorer is the front door to **[Lineage](https://github.com/rexsaurus/Lineage)**, the full family-record
platform. Lineage adds:
- the dashboard;
- story units and bridges;
- the Typst book pipeline;
- the per-chapter research dossiers.

A finished instance runs at [lineage.rexstjohn.com](https://lineage.rexstjohn.com).

MIT licensed. Your family's material is yours, and it never enters this repo.
