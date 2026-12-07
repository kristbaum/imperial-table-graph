# imperial-table-graph

A Claude skill that turns seating arrangements from the Viennese court's
Zeremonialprotokolle (AT-OeSTA/HHStA OMeA ZA-Prot., 1652–1918) into Wikidata
event items, modelled on [Q140068424](https://www.wikidata.org/wiki/Q140068424).

It is a dataset skill on top of
[wikibase-ingest](https://gitlab.wikimedia.org/kristbaum/wikibase-ingest): this
skill holds the knowledge about the source (reading the protocols, the seating
data model, confirmed IDs, Kaiser und Höfe, when a courtier gets an item);
wikibase-ingest brings the ingest file format and the `wikibase-ingest`
command line (candidate generation, verification, triage, preflight,
QuickStatements batches, progress reports). Install both.

- `SKILL.md`: workflow
- `references/data-model.md`: event item, seats (P710 qualifiers), fixed IDs, ingest file conventions, report
- `references/persons.md`: identifying participants (Kaiser und Höfe, P1818) and creating person items
- `references/policy.json`: routing policy for `wikibase-ingest triage`
- `one-off/scrape_series.py`, `one-off/build_series_qs.py`: scrape the series from archivinformationssystem.at and build the book items
- `data/zeremonialprotokolle.json`: all units of the Zeremonialprotokolle series
- `events/<base>/`: one ingest file per event, with its state, batches and report
- `batches/`: series/book batches and events made before the ingest-file workflow

```
<wi>/scripts/wikibase-ingest check     events/<base>/ingest.json
<wi>/scripts/wikibase-ingest preflight events/<base>/ingest.json --write
<wi>/scripts/wikibase-ingest next      events/<base>/ingest.json --urls
<wi>/scripts/wikibase-ingest resolve   events/<base>/ingest.json <QS report CSV>
<wi>/scripts/wikibase-ingest report    events/<base>/ingest.json
```

`<wi>` is the wikibase-ingest skill directory (or `skill/` in a checkout).
`next --urls` writes the batch URLs (`direct_001.qs.url`) next to the batch;
for batches written by hand (`batches/`), use
`<wi>/scripts/wikibase-ingest qs-url <file>.qs`.

## Building the `.skill` file

A `.skill` file is a plain zip archive with `SKILL.md` and `references/` at
the archive root. Rebuild it after editing any of them:

```sh
rm -f imperial-table-graph.skill
zip -r imperial-table-graph.skill SKILL.md references
```
