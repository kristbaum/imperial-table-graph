# imperial-table-graph

A Claude skill that turns seating arrangements from the Viennese court's
Zeremonialprotokolle (AT-OeSTA/HHStA OMeA ZA-Prot., 1652–1918) into Wikidata
event items, modelled on [Q140068424](https://www.wikidata.org/wiki/Q140068424).

It is a dataset skill on top of
[como-game-creator](https://gitlab.wikimedia.org/kristbaum/como-game-creator-skill): this
skill holds the knowledge about the source (reading the protocols, the seating
data model, confirmed IDs, Kaiser und Höfe, when a courtier gets an item);
como-game-creator brings the claim bundle format and the `claim-bundle` tools
(candidate search, verification, routing, QuickStatements batches). Install
both.

- `SKILL.md`: workflow
- `references/data-model.md`: event item, seats (P710 qualifiers), fixed IDs, bundle conventions, report
- `references/persons.md`: identifying participants (Kaiser und Höfe, P1818) and creating person items
- `references/policy.json`: route policy for `claim-bundle route`
- `one-off/scrape_series.py`, `one-off/build_series_qs.py`: scrape the series from archivinformationssystem.at and build the book items
- `data/zeremonialprotokolle.json`: all units of the Zeremonialprotokolle series
- `events/<base>/`: one claim bundle per event, with its state, batches and report
- `batches/`: series/book batches and events made before the claim-bundle workflow

```
<cgc>/scripts/claim-bundle check events/<base>/bundle.json
<cgc>/scripts/claim-bundle next events/<base>/bundle.json
```

`next` writes the batch URLs (`direct_001.qs.url`) next to the batch; for
batches written by hand (`batches/`), use `<cgc>/scripts/claim-bundle qs-url <file>.qs`.

## Building the `.skill` file

A `.skill` file is a plain zip archive with `SKILL.md` and `references/` at
the archive root. Rebuild it after editing any of them:

```sh
rm -f imperial-table-graph.skill
zip -r imperial-table-graph.skill SKILL.md references
```
