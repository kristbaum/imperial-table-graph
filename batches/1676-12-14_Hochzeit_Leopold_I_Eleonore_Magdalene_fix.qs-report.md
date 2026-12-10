# QuickStatements report: repair of Q141776247 (Passau wedding banquet, 14 Dec 1676)

Source: Zeremonialprotokoll 3 (Q141775830), fol. 91, seating drawing.
Batch: `1676-12-14_Hochzeit_Leopold_I_Eleonore_Magdalene_fix.qs`, 17 commands. URL in `.qs.url`.

## What changes
The drawing places the three carvers in the rows between the seated persons. The first batch left them out, so the seat order and the neighbour links skipped over them. This batch:

1. Removes the seven existing P710 statements (re-adding would only stack a second P1545 on each).
2. Re-adds all ten table positions with new seat numbers, ranks, neighbours and opposites.

Run it once. The two `+` lines (Berka, Herberstein) duplicate on a second run. Afterwards the item should have exactly 10 P710 statements, each with one P1545.

## Table
Seat numbering unchanged in direction: from the foot of the Emperor's side (left in the drawing) up to the head, across, then down the Empress's side.

| Seat | Rank | Named as | Item | Opposite |
|---|---|---|---|---|
| 1 | 6 | "Bischoff zu Passau" | Sebastian von Pötting (Q123043) | Wolfgang, Herberstein |
| 2 | 5 | "Erbprintz Johann Wilhelm" | Johann Wilhelm (Q64266) | Wolfgang |
| 3 | 3 | "Hertzog zu Neuburg" | Philipp Wilhelm (Q60514) | Duchess |
| 4 | 8 | "Vorschneider Gr. Dietrichstein" | Philipp Sigmund von Dietrichstein (Q21069432) | – |
| 5 | 1 | "Kayser" | Leopold I (Q150494), bridegroom | – |
| 6 | 2 | "Kayserin" | Eleonore Magdalene (Q57527), bride | – |
| 7 | 4 | "Fraw Hertzogin" | Elisabeth Amalie (Q237761) | Duke |
| 8 | 9 | "Vorschneider Gr. Berka" | somevalue, chamberlain | – |
| 9 | 7 | "Printz Wolfgang" | Wolfgang Georg Friedrich (Q75770) | Johann Wilhelm, Bishop |
| 10 | 10 | "Vorschneider Graf von Herberstein" | somevalue, chamberlain | Bishop |

## Read from the drawing
- Left column, top to bottom: Dietrichstein (at the head corner), Duke, wide gap, Johann Wilhelm, Bishop.
- Right column: Duchess (level with the Duke), Berka just below her, Wolfgang between the levels of Johann Wilhelm and the Bishop, Herberstein level with the Bishop.
- Opposites follow these heights. Dietrichstein and Berka face empty table edge, so novalue.
- The free place between Duke and Johann Wilhelm is not a seat; the neighbour link skips it.

## Derived, not stated
- Ranks 8–10 for the carvers follow whom they served (Majesties, Duke and Duchess, the three princes). They stood and served; "rank" here is a position in the order, not precedence among guests.
- The carvers are modelled as chamberlains (Q264323, "Kayl. Cammerer" in the text). Wikidata has no item for the office of Vorschneider.
- P1932 strings for the carvers are normalised from the drawing and text; check the spellings against the page.

## Ambiguous / not verified
- Seat 4: Q21069432 (1651–1716) is the only Philipp von Dietrichstein of age in 1676 and a brother of the Obersthofmeister Ferdinand Joseph mentioned on the same page. Not confirmed in Kaiser und Höfe; the item has no KH ID.

## No Wikidata item yet
- Graf Anton von Berka, Kayl. Cammerer: no item, no KH ID found on Wikidata.
- Graf Franz Joseph von Herberstein, Kayl. Cammerer: no item, no KH ID found on Wikidata.
