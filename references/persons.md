# Participants: lookup and new person items

Read in Step 3. How to identify a participant, when a participant gets a new
Wikidata item, and how both look in the ingest file. Candidate generation,
verification and triage are wikibase-ingest's
(`<wi>/reference/reconciliation.md`); this file holds the court-specific
knowledge and the bar for this project.

## Kaiser und Höfe (KH): first stop for courtiers

[Kaiser und Höfe](https://kaiserhof.geschichte.lmu.de/) (LMU München, ed.
Mark Hengerer and Gerhard Schön) is a person database of the courtiers of the
Austrian Habsburgs in the 16th and 17th centuries, built from court-staff
lists (Hofstaatsverzeichnisse) and payroll books. About 8,800 persons. Use it
for every courtier, chamberlain, Truchsess, Vorschneider, Mundschenk or
councillor in a seating plan, before and alongside Wikidata.

- Record URL: `https://kaiserhof.geschichte.lmu.de/<5-digit id>`, e.g.
  [13156](https://kaiserhof.geschichte.lmu.de/13156) (Ferdinand Ernst Mollard,
  1648–1716, Hofkammerpräsident).
- A record gives: the normalised name (`Surname, Given names`) with variants,
  birth and death dates and places, offices at court (Hofstaat / Hofamt) with
  their years, relatives up to distant cousins with their own KH links, and
  GND / VIAF / ISNI where known.
- Wikidata property: **`P1818` Kaiser und Höfe ID** (external-id, 5 digits,
  one per item). Its "stated in" item is **`Q107208616`** Kaiser und Höfe.
- Fetch a record with `curl -sL https://kaiserhof.geschichte.lmu.de/<id>` (or
  WebFetch) and read the text. The page is large because of the family tree;
  the offices and identifiers are what you need.
- Finding the record: the site's search is JavaScript-only. Use, in order:
  1. SPARQL for Wikidata items with `P1818` among the candidates (below).
  2. Web search `site:kaiserhof.geschichte.lmu.de <surname>`.
  3. The KH links in the family section of a relative's record (the bride's
     or a known courtier's record often lists the person you need).
  4. Otherwise, ask the user to look the name up on the site and give the ID.

```sparql
# Items already carrying a KH ID, by surname in the label
SELECT ?item ?itemLabel ?kh ?birth ?death WHERE {
  ?item wdt:P1818 ?kh; rdfs:label ?l.
  FILTER(LANG(?l) = "de" && CONTAINS(LCASE(?l), "mollard"))
  OPTIONAL { ?item wdt:P569 ?birth. } OPTIONAL { ?item wdt:P570 ?death. }
  SERVICE wikibase:label { bd:serviceParam wikibase:language "de,mul,en". }
}
```

Spelling differs between the protocol, KH and Wikidata (Mollart / Mollard,
Hoyos / Hoyoß, Frhl. = Fräulein, Frh. = Freiherr). Search on the surname stem
and compare dates and offices, not strings. Put the KH name variants that
are real names of the person into the entity's `aliases` (uploaded with a new
item), and mere spellings of the protocol (Mollart, Hoyoß) into
`search_names` (searched and compared, never uploaded), so the label search
tries them all.

## The person entity

```json
"_:kh:13156": {
  "kind": "person",
  "status": "reconcile",
  "on_no_match": "create",
  "labels": {"de": "Ferdinand Ernst Mollard", "en": "Ferdinand Ernst Mollard"},
  "descriptions": {"de": "österreichischer Hofbeamter (1648–1716)", "en": "Austrian courtier (1648–1716)"},
  "aliases": {"de": ["Ferdinand Ernst von Mollart"]},
  "search_names": {"de": ["Graf von Mollart"]},
  "types": ["Q5"],
  "attributes": [
    {"property": "P1818", "value": {"type": "string", "value": "13156"}},
    {"property": "P227", "value": {"type": "string", "value": "1041885512"}},
    {"property": "P569", "value": {"type": "time", "time": "+1648-00-00T00:00:00Z", "precision": 9}},
    {"property": "P570", "value": {"type": "time", "time": "+1716-08-08T00:00:00Z", "precision": 11}}
  ],
  "source": "src:kh-13156",
  "quote": "Vorschneider Graf von Mollart"
}
```

`P1818` in the attributes makes `candidates --method identifier` find an item
that already has the KH ID, and makes `verify` rule out items carrying a
different one. `on_no_match` is `create` only if the person meets the bar
below; otherwise there is no entity at all (the seat is `somevalue`).

`references/policy.json` matches automatically (`wikibase-ingest triage`) on
a verified identifier, or on name + class + both life dates. Everything else
you decide yourself with the rules below and record with `wikibase-ingest
decide <ingest> _:kh:<id>=Q… --reason "…"`, the reason naming the evidence
(KH offices, dates, family). Evidence only you can read (a KH office, a
family link) goes onto the candidate as `asserted`; it never makes a match
automatic.

## Does the person match?

A KH record or Wikidata item matches a seat when all of these hold:

1. The surname and title (Graf, Freiherr …) fit the protocol's wording.
2. The person was alive and of age at the event date.
3. Nothing contradicts the office in the protocol. Best case: KH lists that
   office (Vorschneider, Truchsess, Kämmerer …) for years around the event.

Two or more records fit equally → `somevalue`, candidates in the report
(the ⛔ in Step 3 still applies).

## When to create a new person item

Create one when the person is identified but has no Wikidata item, **and** at
least one of these external sources describes them:

- a KH record (the normal case),
- a GND record,
- another authority or printed reference with life dates (e.g. Wurzbach,
  a genealogical handbook) that you can cite with a URL.

And the new item can carry, from that source, at least: a full name (given
name + surname), and a birth or a death year.

Do **not** create an item from the protocol text alone. "Vorschneider Frh.
Hoyos" names a family and an office, not a person: without a KH or GND record
pinning down which Hoyos it is, the seat stays `somevalue` + `P39` + `P1932`
and goes under "No Wikidata item yet" in the report.

Absence is established by the searches the pipeline records in the entity's
`searches` (`identifier` on `P1818` and `P227`, `label` with the KH name and
its variants). An item found without `P1818` → match it and add the KH ID
(below), don't create.

## The person item

Everything comes from the KH record (or the other source); nothing from
guesswork. Leave out what the source doesn't give. Labels, descriptions and
aliases go on the entity (above); these are claims with the person as
subject, route `direct`, `only_if_created: true` except the identifiers:

| Fact | Claim | Reference |
|---|---|---|
| Instance of | `P31 Q5` | no |
| Sex or gender | `P21 Q6581097` male / `Q6581072` female, only if the source makes it clear | `src:kh-<id>` |
| Birth / death | `P569` / `P570`, precision 9 for a year, 11 for a full date | `src:kh-<id>` |
| Birth / death place | `P19` / `P20`, only if the place has an item you confirmed | `src:kh-<id>` |
| KH ID | `P1818 "<id>"` | no |
| GND / VIAF | `P227 "<id>"` / `P214 "<id>"`, as linked from the KH record | no |
| Office | `P39 <office>`, only offices in the fixed-ID table or ones you confirmed, with `P580`/`P582` years if KH gives them | `src:kh-<id>` |
| Father / mother | `P22` / `P25`, only if that parent has an item already | `src:kh-<id>` |

Description: "österreichischer Hofbeamter (1648–1716)" / "Austrian courtier
(1648–1716)"; use the KH headline office if there is one
(`Hofkammerpräsident` → "Präsident der Hofkammer").

A fact taken from the protocol itself (e.g. "Vorschneider in 1673") cites
the protocol source with its folio instead.

## Enriching existing items

A matched participant whose item lacks the KH ID (or the GND ID KH gives)
gets a claim `P1818 "<id>"` (`P227 "<id>"`) with the person entity as
subject, route `direct`. Only when the match is certain (dates, office and
family agree).

## Report additions

In `report.md`, add:

```markdown
## New person items
| Seat | Named as | New item | Source |
|---|---|---|---|
| 6 | "Vorschneider Graf von Mollart" | Ferdinand Ernst Mollard (1648–1716) | KH 13156 |

## KH IDs added to existing items
- Q… ← KH …
```

And in the Table section, give the KH ID next to every participant that has
one.
