# Lineage Explorer

**Use this prompt index to power up your genealogical research.**

Lineage Explorer is a local console for doing family-history research with Claude Code. It is one page of nine
sequential steps, each a single mega prompt. Press a step's button to copy its prompt, paste it into Claude Code in this
repo, and tick the step when Claude is done. The files each step creates appear under it as links, and the
**Relatives**, **Sources** and **Photos** tabs show everything Claude has found.

It assumes Claude Code has a folder, or a link to a Google Drive folder, containing a pile of ancestral material of some
sort: scans, photos, certificates, letters, books, notes or family-tree exports.

## Start

```bash
git clone https://github.com/Verafyai/lineage-explorer.git
cd lineage-explorer
claude                      # open Claude Code here
python3 serve.py            # in another terminal (or ask Claude to run it)
```

Open <http://localhost:8787>. It needs nothing beyond Python 3 and runs only on your machine.

## The nine steps

| Step | What it does | What it creates |
|---|---|---|
| 1. Establish | Connects Google Cloud Console and Google Drive (walking you through it), and sets up a private folder structure and empty indexes. | data index, relatives index, sources tree, artifacts, photos, books |
| 2. Scan and extract | Reads every file in your data folder, keeps the originals, transcribes them, and fills the indexes. | your relatives and sources |
| 3. Family tree | Builds the full genealogy tree, each link backed by a source, and finds the brick walls. | `tree.json`, a GEDCOM export |
| 4. Familypedia | A Wikipedia-style page for every relative, footnoted. | `familypedia/` |
| 5. Photos | Gathers, deduplicates and labels every photo (who, where, when) into albums. | the gallery |
| 6. Weekly update | A weekly family newsletter written from what changed, on a schedule, with a subscriber list. | `updates/` |
| 7. The book | A chapter per relative, assembled into a book with plates, sources and an index. | `book/` |
| 8. Outreach | Works out each relative's missing records and drafts requests to the archives, churches and libraries that hold them; then broadens, deepens and ingests the replies. | `outreach/`, `leads/` |
| 9. Deploy | Publishes your family's Lineage site to Vercel on your own domain (preview first, password or public as you choose), with living people and private material left out. | `site/`, `deploy.json` |

The missing records step 8 checks for: birth, baptism, marriage and death certificates and records, burials, census
entries, newspaper clippings, ship and passenger lists, immigration and naturalization, military, prison and court,
school and academic records, and books that mention them.

## Your data stays private

Everything Claude finds goes into `data/`, which is **gitignored**, and into a Drive folder shared with no one.
Credentials live outside the repo. The file formats are in [docs/SCHEMA.md](docs/SCHEMA.md).

Every prompt can carry the same ground rules: cite every fact, keep conflicts, obey robots.txt, no logins, CAPTCHAs or
paywalls, never pay or submit anything, send emails only after you approve them, keep keys out of the repo, and keep
living people private.

## Changing the steps

Click any prompt to copy it, or press **Edit** to change it in place; **+ Add your own prompt** pastes in a giga prompt of your own. Your edits are saved locally in `prompts/custom.json` (gitignored); **Reset to original** undoes them. The built-in steps live in [prompts/prompts.json](prompts/prompts.json): each has a `prompt`, `inputs` (the boxes on the page,
filled into `{{placeholders}}`), `outputs` (the files it creates) and optional `followups`. Edit it and reload.

Part of [Lineage](https://lineage.rexstjohn.com).
