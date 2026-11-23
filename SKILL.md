---
name: imperial-table-graph
description: >-
  Turn a seating arrangement recorded in a historical source — above all the
  Viennese court's Zeremonialprotokolle (AT-OeStA/HHStA OMeA ZA-Prot.,
  1652–1918) — into a Wikidata event item whose participants (P710) carry
  seat number, precedence rank, neighbours and the person seated opposite.
  Use whenever the user gives a transcription, excerpt or description of a
  court banquet, wedding table, Hoftafel, offene Tafel, Tafelordnung,
  Sitzordnung or seating plan and wants it on Wikidata, or says "extract the
  seating", "make a QuickStatements batch for this table", "create the
  wedding item like Q140068424". Identifies courtiers via the Kaiser und
  Höfe database (kaiserhof.geschichte.lmu.de, P1818) and creates person items
  for well-documented participants who have none. Builds on the
  como-game-creator skill: writes a claim bundle and uses its claim-bundle
  tools for verification and QuickStatements 3.0 batches.
---

# Seating arrangement → Wikidata event item

Input: a source text (transcription, excerpt, or a description of a seating
drawing) for one event, plus its archival location (volume, folio). Reference
item: [Q140068424](https://www.wikidata.org/wiki/Q140068424), the 1685 wedding
of Max II Emanuel and Maria Antonia.

## Division of labour

This skill knows the source and the domain: how to read a Zeremonialprotokoll,
the seating data model, the confirmed IDs (books, offices, event types), the
Kaiser und Höfe database and when a courtier gets an item. Everything generic
comes from the **como-game-creator** skill: the claim bundle format,
temporary ids for items that don't exist yet, candidate search, `verify`,
`route`, `check`, the QuickStatements batches (`next`/`resolve`) and, if ever
needed, Como games. Load it alongside this one; `<cgc>` below is its
directory, `<cgc>/scripts/claim-bundle` its command line.

Don't hand-write QuickStatements lines or placeholders: the bundle and
`claim-bundle next` produce them. Where this skill and como-game-creator
disagree, see `<cgc>/reference/dataset-skills.md`, "When both skills are
active".

## Files

`<base>` = `YYYY-MM-DD_<short event name>` with underscores
(`1685-07-15_Hochzeit_Max_Emanuel_Maria_Antonia`). Everything goes into
`events/<base>/`:

| File | Written by | Spec |
|---|---|---|
| `bundle.json` | you, Steps 2–4 | `references/data-model.md`, `<cgc>/reference/claim-bundle.md` |
| `bundle.state.json` | `claim-bundle` | – |
| `batches/direct_NNN.qs` (+ `.qs.url` batch URLs, `.md` review sheet) | `claim-bundle next` / `resolve` | – |
| `report.md` | you, Step 5 | `references/data-model.md`, "Report" |

## Working rules

- Run Steps 1–6 in one go. Stop only at the ⛔ points.
- Read each reference file once, when its step starts.
- Send independent lookups in parallel.
- Never invent persons, offices, dates, QIDs or PIDs. Anything the text does
  not say stays out of the bundle and goes into the report.

## Step 1 — Read the source

> TODO: refine once the first text sample from the Zeremonialprotokolle is
> available (typical wording, abbreviations, how seats are enumerated, how
> drawings are described).

From the text, note:

1. **Event**: kind (wedding, banquet, public dining, baptism …), date, place
   (palace, room), host.
2. **Source location**: the book (`ZA-Prot. 4`), folio (`140r`) or image
   number, and the Commons file of the page if there is one. Look the book up
   in `data/zeremonialprotokolle.json` (years covered, archive URL, image
   number where each year starts) and take its QID from the book table in
   `references/data-model.md` (books 1–17, 1652–1740).
3. **Table geometry**: table shape, which side is the head, and the direction
   in which the source counts or draws the seats.

⛔ The text describes several tables or events → ask which one to do, or do
one bundle per table/event.

⛔ The event falls outside 1652–1740 (books 1–17) → ask before going on.

## Step 2 — Seating ledger

One line per seat, in the order the source gives them:

```
SEAT 6 | "Ihre Kays. May." | rank 1 | Leopold I | role – | office – | opp none
SEAT 4 | "die Durchl. Braut" | rank 4 | Maria Antonia | role bride | office – | opp 8
SEAT 1 | "ein Truchsess"   | rank 10 | (unnamed) | role – | office seneschal | opp 11
PROBLEM unclear | seat 9: "Cammerherr" – which one?
```

- **Seat numbers** (`P1545`) run 1…n along the table in one direction; keep
  that direction for the whole event and state it in the report. Neighbours
  (`P155`/`P156`) follow from it: seat n−1 and n+1.
- **Rank** (`P1352`) is the order of precedence, 1 = highest. Take it from
  the text if stated; otherwise derive it from the seating logic of the source
  and mark it as derived in the report.
- **Opposite** (`P461`): only for seats with a seat across the table.
- Keep the name exactly as written: it becomes `P1932` (object named as).

## Step 3 — Identify persons and offices

Read `references/persons.md`. The domain rules are there: Kaiser und Höfe
(KH) for every courtier, what makes a match, when a person gets a new item.
The mechanics are como-game-creator's (`<cgc>/reference/reconciliation.md`).

1. Every named participant you may identify becomes a bundle entity
   (`kind: person`, `types: ["Q5"]`), with what the protocol and KH say as
   `facts` (`P1818`, `P227`, `P569`, `P570`).
2. Find candidates: `claim-bundle candidates events/<base>/bundle.json
   --method identifier --write` (finds items carrying the KH or GND ID), then
   `--method label --write` for the rest. Add any item you found with
   `search_items` or SPARQL as a candidate yourself.
3. `claim-bundle verify … --write`, then `claim-bundle route …
   --policy references/policy.json --write`. Read every candidate against
   the match rules in `references/persons.md`; set `status: match` + `qid`
   (with `route_reason`) where they hold.
4. Offices and roles (`P39`, `P3831`): reuse the QIDs in
   `references/data-model.md`, otherwise `search_items` + `get_statements`.
5. ⛔ A person matches several items or KH records equally well → don't pick
   one; remove the entity, make the seat `somevalue` with the office, and list
   the candidates in the report.
6. Identified in KH (or GND, or another citable reference) with full name and
   a birth or death year, but no item → `status: create` with its claims
   (`references/persons.md`). A matched item without `P1818` gets a claim
   adding the KH ID.
7. Not enough for an item (only family name and office, no KH/GND record) →
   no entity: the seat is `somevalue` + `P39`/`P1932`; list under "No
   Wikidata item yet".

## Step 4 — Event and seats in the bundle

Read `references/data-model.md`.

1. Check that no event item exists yet (`search_items` for the event, and a
   SPARQL query for items with `P710` of the main persons and the same
   `P585`). Exists → `_:event` gets `status: match` and the QID; the batch
   then updates it. Otherwise `status: create`.
2. Write the event claims and one `P710` claim per seat, with all qualifiers,
   neighbours and the protocol reference, as the data model says. Persons are
   referred to by their temporary ids, also in `P155`/`P156`/`P461`.
3. `claim-bundle check events/<base>/bundle.json` until it passes.

## Step 5 — Batches and report

1. `claim-bundle next events/<base>/bundle.json`. It writes the batch, its
   URLs (`.qs.url`, open them in order) and a review sheet. Read the batch
   and the sheet; compare with the example in `references/data-model.md`.
2. Write `events/<base>/report.md` (`references/data-model.md`, "Report").

When new persons are created, the first batch holds them and the event with
every seat that doesn't point to one of them; the other seats wait in
`batches/direct_pending.qs`. After the batch has run: `claim-bundle resolve
events/<base>/bundle.json <QS report CSV>`, then `next` again writes the
remaining seats with the new QIDs.

After the last batch, check on the item that the number of `P710` statements
equals the number of seats and each has exactly one `P1545`.

## Step 6 — Hand over

In the final message: name the files, give the batch URL(s) in run order,
say whether a `resolve` + `next` round follows, and list the open questions
from the report. Then stop.
