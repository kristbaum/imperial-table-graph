# QuickStatements report: Hochzeit von Leopold I. und Eleonore Magdalene von der Pfalz (December 1676, Passau)

Source: Zeremonialprotokoll 3 (Q141775830), fol. 89v–90v (text), fol. 91 (drawing).
Batch: `1676-12-14_Hochzeit_Leopold_I_Eleonore_Magdalene.qs`, 2 commands, **update** of the existing item
[Q141776247](https://www.wikidata.org/wiki/Q141776247). URL in `…​.qs.url`.

## The event item already exists
Q141776247 already carries all ten places of the drawing with seat number, rank, neighbours,
opposite and `P1932`, referenced to fol. 91. The ledger built from this transcription matches it
seat for seat, so nothing is re-created. The only thing the running text adds is the given names
of the three carvers; the batch uses that for seat 8.

## Table
Seat numbering: U-shaped, as on the item: up the Emperor's right-hand side (left in the drawing)
from the foot of the table, across the head, down the Empress's side.

| Seat | Rank | Named as (drawing / text) | Item | KH | Role / office |
|---|---|---|---|---|---|
| 1 | 6 | "Bischoff zu Passaw" | Sebastian von Pötting (Q123043) | – | Bishop of Passau |
| 2 | 5 | "Erb Printz Johann Wilhelm" | Johann Wilhelm (Q64266) | – | – |
| – | – | "so daß gar woll ein platz zum Sitzen offen" | empty place between seats 2 and 3, not a statement | | |
| 3 | 3 | "Hertzog zu Neuburg" / "Pfaltzgraffe Philipp Wilhelm" | Philipp Wilhelm (Q60514) | – | – |
| 4 | 8 | "Vorschneider Gr. Dietrichstein" / "Kayl. Cammerer graff Philipp von Dietrichstain" | Philipp Sigmund von Dietrichstein (Q21069432) | not checked | chamberlain; carves for Their Majesties, standing |
| 5 | 1 | "Kayser" | Leopold I (Q150494) | – | bridegroom |
| 6 | 2 | "Kayserin" | Eleonore Magdalene (Q57527) | – | bride |
| 7 | 4 | "Fraw Hertzogin" | Elisabeth Amalie of Hesse-Darmstadt (Q237761) | – | – |
| 8 | 9 | "Vorschneider Gr. Berckha" / "Graff Antoni[us] v. Berka, Kayl. Camerer" | **new: Franz Anton Berka von Dubá (Q59248239)**, was `somevalue` | not checked | chamberlain; carves for Duke and Duchess, standing |
| 9 | 7 | "Printz Wolffgang" | Wolfgang Georg Friedrich (Q75770) | – | – |
| 10 | 10 | "Vorschneider Graf von Herberstein" / "Graff Frantz Joseph von Herberstein Kayl. Cammerer" | `somevalue` (unchanged) | not checked | chamberlain; carves for the three princes, standing |

## What the batch does
1. `-Q141776247 P710 somevalue` removes the first `somevalue` participant. On the item the first
   one in statement order is seat 8 (Berka); seat 10 (Herberstein) comes after seat 9.
2. Re-adds seat 8 with Q59248239 and the same qualifiers as before.

**Check after the run:** 10 `P710` statements, seat 10 still there. If the removal hit seat 10
instead, restore it with
`+Q141776247	P710	somevalue	P1545	"10"	P1352	10	P39	Q264323	P155	Q75770	P156	novalue	P461	Q123043	P1932	"Vorschneider Graf von Herberstein"	S248	Q141775830	S7416	"91"`
and delete the leftover seat-8 `somevalue` by hand.

Safer alternative without the batch: on Q141776247, edit the seat-8 statement and replace
"unknown value" with Q59248239 (one edit).

**Manual follow-up either way** (QuickStatements cannot replace a qualifier value):
- seat 7 (Q237761): `P156` unknown value → Q59248239
- seat 9 (Q75770): `P155` unknown value → Q59248239

## Derived, not stated
- Ranks 5–10 are derived from the seating order and the chairs (armchairs for the Majesties,
  backed chairs for Duke and Duchess, stools for the three princes); the text states no ranking.
- Berka = Franz Anton Berka von Dubá: the text gives only "Graff Antoni[us] v. Berka, Kayl.
  Camerer". Q59248239 (GND 1075079411, d. 1706, imperial diplomat) is the only Count Berka of
  that name found on Wikidata; birth year there is 1635 or 1649, adult in 1676 either way.
  Not confirmed against Kaiser und Höfe.
- Day of the event: this excerpt says only "Monath Decemb. … Im Jahr 1676"; 14 December is
  what the item already has.

## No Wikidata item yet
- Seat 10, Graf Franz Joseph von Herberstein, kaiserlicher Kämmerer: no item found (label and
  family searches). Stays `somevalue`. A new item needs a KH or GND record with life dates.

## Open questions
- **Kaiser und Höfe could not be reached from this session** (site blocked for the tools here).
  Needed: the KH IDs, if any, of Philipp Sigmund Dietrichstein (1651–1716), Franz Anton Berka
  and Franz Joseph Herberstein. With them: `P1818` on Q21069432 and Q59248239, and a new person
  item for Herberstein, after which seat 10 can be filled the same way as seat 8.
- Vorschneider: the three carvers carry `P39` chamberlain (Q264323). No Wikidata item for the
  office of Vorschneider (carver) was found; the 1673 item uses seneschal (Q1138622) for two of
  its carvers. Decide on one modelling for both.
- `P276` is the Residenz complex (Q2145646). In 1676 only the Alte Residenz (Q436151) existed;
  the text says "Im langen Saale der Bischoffl. Residenz". Not changed.
- No `P18` on the item: Commons file of fol. 91 unknown (Commons not reachable from here).
- Bishop, seat 1: on the item he is opposite Prince Wolfgang (text) and also an unknown value
  (the carver Herberstein, drawing). Seat 10 has `P461` = the bishop. Left as is.
- Not at the table, so not in the batch: Fürst Ferdinand von Dietrichstein, Obersthofmeister of
  the Empress (Q117116, KH 10085), who hands her the towel at the hand-washing.
- Transcription: OCR readings such as "Graff Antonig s. Berka" and "Pretz Wolfl-gang" were read
  as "Antoni v. Berka" and "Printz Wolffgang"; check against the page.
