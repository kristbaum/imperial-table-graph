# Data model: the event item and its seats

Read in Step 4. What a seating event looks like on Wikidata, how to write it
as an ingest file, and the IDs confirmed for this project. The ingest file
format itself, QuickStatements syntax and batching are wikibase-ingest's
(`<wi>/reference/ingest-file.md`); this file only says what goes in.

## Inputs

1. The seating ledger (Step 2) and the person entities (Step 3).
2. The source location: book (volume) of the Zeremonialprotokolle, folio or
   image number, Commons file. `data/zeremonialprotokolle.json` lists every
   book with its signature, years, archive URL and, in `comments`, the image
   number where each year's entries begin.

## Fixed IDs

| What | ID | Note |
|---|---|---|
| Zeremonialprotokolle (series) | `Q141775585` | |
| Zeremonialprotokoll book *n* | see below | one item per book, `P179` series + `P1545` *n* |
| Österreichisches Staatsarchiv | `Q306721` | HHStA has no item of its own |
| Hofburg, Vienna | `Q46242` | |
| royal wedding | `Q63442071` | |
| banquet | `Q626066` | |
| state banquet | `Q7603676` | |
| bridegroom / bride | `Q854830` / `Q353673` | `P3831` roles |
| chamberlain (Kammerherr) | `Q264323` | `P39` |
| seneschal (Truchsess) | `Q1138622` | `P39` |
| senior chamberlain (Obersthofmeister) | `Q2790613` | `P39` |
| ambassador of Spain | `Q6348379` | `P39` |
| envoy of the Republic of Venice | `Q110620657` | `P39` |
| Kaiser und Höfe (database) | `Q107208616` | `P248` for facts from a KH record, with `P1818` the KH ID; see `references/persons.md` |
| human / male / female | `Q5` / `Q6581097` / `Q6581072` | new person items |

Add new IDs here when you confirm them.

### Books (`P248` / `P1343`)

The project covers books 1–17 (1652–1740). Use the book whose years contain
the event date; at a boundary year (1674) check the folio against the archive.

| Book | Years | QID |
|---|---|---|
| 1 | 1652–1659 | `Q141775828` |
| 2 | 1660–1674 | `Q141775829` |
| 3 | 1674–1681 | `Q141775830` |
| 4 | 1681–1691 | `Q141775831` |
| 5 | 1692–1699 | `Q141775832` |
| 6 | 1700–1709 | `Q141775833` |
| 7 | 1710–1712 | `Q141775834` |
| 8 | 1713–1715 | `Q141775835` |
| 9 | 1716 | `Q141775836` |
| 10 | 1717–1719 | `Q141775837` |
| 11 | 1720–1722 | `Q141775838` |
| 12 | 1723–1724 | `Q141775840` |
| 13 | 1725–1727 | `Q141775841` |
| 14 | 1728–1731 | `Q141775842` |
| 15 | 1732–1734 | `Q141775843` |
| 16 | 1735–1738 | `Q141775844` |
| 17 | 1739–1740 | `Q141775845` |

Event outside 1652–1740 → stop and ask. Query for re-checking (all parts of
the series with their `P1545` ordinal):

```sparql
SELECT ?ordinal ?part ?partLabel WHERE {
  ?part p:P179 ?s. ?s ps:P179 wd:Q141775585.
  OPTIONAL { ?s pq:P1545 ?ordinal. }
  SERVICE wikibase:label { bd:serviceParam wikibase:language "de,mul,en". }
}
ORDER BY (COALESCE(xsd:integer(REPLACE(?ordinal, "^([0-9]+).*$", "$1")), 999999999)) ?ordinal
```

## Ingest file conventions

| Key | Value |
|---|---|
| `format`, `version` | `"wikibase-ingest"`, `2` |
| `id` | `<base>` |
| `project` | `Zeremonialprotokolle – <event>` |
| `origin` | `dem Zeremonialprotokoll <n>, fol. <folio>` |
| `language` | `de` |
| `min_statements` | default (2); `create_requires` default (`P31`) |
| entity ids | `_:event`; persons `_:kh:<KH id>`, or `_:p:<surname>-<given name>` without one |
| claim ids | `event:<P>` for event statements, `seat:<n>` for seats, `<entity id without _:>:<P>` for person statements |
| routes | `direct` on every claim, set by hand with a `route_reason` (the protocol or KH record it comes from). No games, no audit sample (`references/policy.json`); `create_route: direct`, because the bar for new persons (`references/persons.md`) is already checked before an entity may be created |

### Sources

One source for the protocol book, one per KH record used:

```json
"src:za-<n>": {
  "label": "Zeremonialprotokoll <n>",
  "url": "<archive URL of the book>",
  "snaks": [{"property": "P248", "value": "Q<book n>"}]
},
"src:kh-<id>": {
  "label": "Kaiser und Höfe <id>",
  "url": "https://kaiserhof.geschichte.lmu.de/<id>",
  "snaks": [{"property": "P248", "value": "Q107208616"},
            {"property": "P1818", "value": {"type": "string", "value": "<id>"}},
            {"property": "P813", "value": {"type": "time", "time": "+<today>T00:00:00Z", "precision": 11}}]
}
```

A claim citing the protocol adds the folio to its reference:
`"reference": {"source": "src:za-<n>", "snaks": [{"property": "P7416", "value":
{"type": "string", "value": "<folio>"}}]}`. `P248` is the book, not the
series. No folio given, only the image number of the digitised copy →
`P958` (section) `"Bild <number>"` instead of `P7416`. Don't repeat the
archive URL: it is on the book item.

## Event item (`_:event`)

Labels and descriptions on the entity; the rest as claims.

| Fact | Where | Ref |
|---|---|---|
| Label | `labels`: `de` "Hochzeit von X und Y", `en` "wedding of X and Y" | – |
| Description | `descriptions`: `de` "Hochzeit 1685 in Wien", `en` "1685 wedding in Vienna" | – |
| Instance of | `P31` event type (table above) | no |
| Location | `P276` palace or room | yes |
| Date | `P585` time, precision 11 if the day is known | yes |
| Image | `P18` Commons file of the protocol page, string, without `File:` | no |
| Described by source | `P1343` the book, qualifier `P7416` folio | no |
| Participants | `P710`, one claim per seat (below) | yes |

## Participants (P710)

One claim per seat. Main value: the person's temporary id, or
`{"type": "somevalue"}` when the text gives only an office or the person
can't be identified.

| Qualifier | Meaning | Value |
|---|---|---|
| `P1545` series ordinal | seat number | string `"1"` … `"n"` |
| `P1352` ranking | precedence, 1 = highest | quantity `{"type": "quantity", "amount": "1"}` |
| `P155` follows | person in seat n−1 | temporary id / `somevalue` (unnamed person) / `novalue` (end of table) |
| `P156` followed by | person in seat n+1 | same |
| `P461` opposite of | person in the seat across | temporary id / `somevalue` (unnamed) / `novalue` (nobody across) |
| `P3831` object has role | role in this event | e.g. bride, bridegroom; only if the role is specific to the event |
| `P39` position held | office the person sits as | e.g. chamberlain; for unnamed persons always, for named ones if the text says so |
| `P1932` object named as | name/title exactly as in the source | string; optional |

Every seat gets `P1545`, `P1352`, `P155`, `P156` and `P461`. Set an
end-of-table seat's outer neighbour to `novalue`, not by leaving it out.
Each unnamed seat is its own claim; `wikibase-ingest next` keeps them apart
on upload with a `+` prefix (wikibase-ingest, `reference/ingest-file.md`,
"The loop"). Such lines aren't idempotent: upload each batch once.

```json
{"id": "seat:1", "subject": "_:event", "property": "P710", "value": {"type": "somevalue"},
 "qualifiers": [
   {"property": "P1545", "value": {"type": "string", "value": "1"}},
   {"property": "P1352", "value": {"type": "quantity", "amount": "10"}},
   {"property": "P39", "value": "Q1138622"},
   {"property": "P155", "value": {"type": "novalue"}},
   {"property": "P156", "value": "_:ronquillo"},
   {"property": "P461", "value": {"type": "somevalue"}},
   {"property": "P1932", "value": {"type": "string", "value": "ein Truchsess"}}],
 "reference": {"source": "src:za-4", "snaks": [{"property": "P7416", "value": {"type": "string", "value": "140"}}]},
 "route": "direct", "extraction": "table", "route_reason": "seat 1 of the seating plan, fol. 140"}
```

## Expected batch (Q140068424, rebuilt; do not run, the item exists)

What `wikibase-ingest next` should write for the 1685 wedding when every named
participant already has an item. Compare your batch with it. `<REF>` =
`S248	Q141775831	S7416	"140"`.

```
CREATE
LAST	Len	"wedding of Maximilian II Emanuel, Elector of Bavaria and Maria Antonia, Archduchess of Austria"
LAST	Den	"1685 wedding in Vienna"
LAST	P31	Q63442071
LAST	P276	Q46242	<REF>
LAST	P585	+1685-07-15T00:00:00Z/11	<REF>
LAST	P18	"AT-OeStA-HHStA OMeA ZA-Prot 4 Zeremonialprotokoll (Protocollum Aulicum in Ceremonialibus) 1681 - 1691 (Buch), fol. 140.jpg"
LAST	P1343	Q141775831	P7416	"140"
+LAST	P710	somevalue	P1545	"1"	P1352	10	P39	Q1138622	P155	novalue	P156	Q29530401	P461	somevalue	<REF>
LAST	P710	Q29530401	P1545	"2"	P1352	8	P39	Q6348379	P155	somevalue	P156	somevalue	P461	somevalue	<REF>
+LAST	P710	somevalue	P1545	"3"	P1352	6	P39	Q264323	P155	Q29530401	P156	Q234379	P461	somevalue	<REF>
LAST	P710	Q234379	P1545	"4"	P1352	4	P3831	Q353673	P155	somevalue	P156	Q57527	P461	Q57628	<REF>
LAST	P710	Q57527	P1545	"5"	P1352	2	P155	Q234379	P156	Q150494	P461	novalue	<REF>
LAST	P710	Q150494	P1545	"6"	P1352	1	P155	Q57527	P156	Q237463	P461	novalue	<REF>
LAST	P710	Q237463	P1545	"7"	P1352	3	P155	Q150494	P156	Q57628	P461	novalue	<REF>
LAST	P710	Q57628	P1545	"8"	P1352	5	P3831	Q854830	P155	Q237463	P156	somevalue	P461	Q234379	<REF>
+LAST	P710	somevalue	P1545	"9"	P1352	7	P39	Q264323	P155	Q57628	P156	somevalue	P461	somevalue	<REF>
+LAST	P710	somevalue	P1545	"10"	P1352	9	P39	Q110620657	P155	somevalue	P156	somevalue	P461	Q29530401	<REF>
+LAST	P710	somevalue	P1545	"11"	P1352	11	P39	Q1138622	P155	somevalue	P156	novalue	P461	somevalue	<REF>
```

Seats 5–7 are the head of the table (Empress Eleonore Magdalene, Leopold I,
Dowager Empress Eleonora Gonzaga); nobody sits across from them.

Repairing an item whose unnamed seats were merged into one `P710 somevalue`
(as happened on Q141775864 before `next` wrote the `+`): remove it with
`-Q…	P710	somevalue`, then add the seats again with an ingest file whose
`_:event` is `status: match`.

## Series and book items (one-off setup)

The source items exist once and are shared by every event:

- **Series** `Zeremonialprotokolle` (archive ID 1007): `P31` series (`Q3511132`),
  `P195`/`P217`, covered period 1652–1918. Batch `batches/Zeremonialprotokolle.qs`.
- **Books**: one item per direct child of the series (`ZA-Prot. 1` … `154`,
  plus `54a`, `62a`; 156 books): `P31` volume (+ manuscript where the page says
  Handschrift), `P1476` title, `P179` series + `P1545` number, `P195`/`P217`,
  `P7103`/`P7104` covered period, `P407` language, `P186` material, `P973`
  archive URL. All from the archive's detail pages, scraped into
  `data/zeremonialprotokolle.json`. Sub-units inside books 125–135
  (`ZA-Prot. 125-1` …) are left out.

Order:

1. Run `batches/Zeremonialprotokolle.qs`; note the new QID.
2. `python3 one-off/build_series_qs.py books data/zeremonialprotokolle.json <series QID> batches/Zeremonialprotokolle_books.qs`,
   then `wikibase-ingest qs-url` on it (about 50 URLs; open them in order, or paste
   the `.qs` file into QuickStatements in one go).
3. Once all books exist: `one-off/build_series_qs.py links … batches/Zeremonialprotokolle_links.qs`
   adds `P155`/`P156` (previous/next book) as qualifiers on each book's `P179`.
4. Put the series and book QIDs into the tables of fixed IDs above (done for
   the series `Q141775585` and books 1–17).

Re-scrape with `python3 one-off/scrape_series.py 4001929 "AT-OeStA/HHStA OMeA ZA-Prot." data/zeremonialprotokolle.json`.

## Report (`report.md`)

For the person who runs the batch; the pipeline's review sheets list the
lines, this report explains the table. Leave out empty sections.

```markdown
# Seating report: <event> (<date>)

Source: Zeremonialprotokoll <n> (Q…), fol. <folio>.
Ingest file: `events/<base>/ingest.json`. Batches: `direct_001.qs` (URL in `.qs.url`)<, then `resolve` for seats with new persons>.

## Table
Seat numbering: <direction, e.g. "left to right from the host's view, as drawn">.

| Seat | Rank | Named as | Item | KH | Role / office |
|---|---|---|---|---|---|
| 6 | 1 | "Ihre Kays. May." | Leopold I (Q150494) | – | – |

## Derived, not stated
- Ranks 6–11 derived from the seating order, not given in the text.

## Ambiguous persons
- Seat 9 "Cammerherr Graf Harrach": Q… or Q…; set to somevalue.

## No Wikidata item yet
- …

## Open questions
- …
```

Add the sections from `references/persons.md`, "Report additions".
