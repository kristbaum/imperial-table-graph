# QuickStatements-Bericht: Hochzeitsmahl Fürstenberg-Meßkirch / Schwarzenberg (10. Februar 1699)

Quelle: Zeremonialprotokoll 5 (Q141775832, ZA-Prot. 5, 1692–1699), fol. 550 (Zeichnung auf der gegenüberliegenden Seite).
Batch: `1699-02-10_Hochzeitsmahl_Fuerstenberg_Schwarzenberg.qs`, 18 Befehle (CREATE + 8 Angaben zum Ereignis + 9 Plätze). URL in `….qs.url`.
Kein Personen-Batch nötig.

## Tafel

U-förmige Tafel. Acht Personen sitzen an der Außenseite der oberen Langseite, die Braut und der Bräutigam in der Mitte; der Brautvater (9) sitzt allein an der Innenseite, ihnen gegenüber.
Sitznummern (`P1545`): von links nach rechts wie gezeichnet (Quelle: 7 5 3 1 2 4 6 8), dann Platz 9 innen.
Rang (`P1352`): die Nummern der Quelle (1 = Braut … 9 = Brautvater).

| Platz | Rang (Nr. der Quelle) | Benannt als | Item | KH | Rolle / Amt |
|---|---|---|---|---|---|
| 1 | 7 | „Päbstl. Nuntius“ | Andrea Santacroce (Q716891) | – | Apostolischer Nuntius beim Kaiser (Q110602629) |
| 2 | 5 | „Cardinal Colonits“ | Leopold Karl von Kollonitsch (Q695352) | 12979 | Kardinal (Q45722) |
| 3 | 3 | „Kayl. Obrist Hoffmeisterin“ | somevalue | – | – (kein Amts-Item gefunden) |
| 4 | 1 | „braut“ | Maria Franziska zu Schwarzenberg (Q131429323) | – | Braut (Q353673) |
| 5 | 2 | „braütigamb“ | Karl Egon Eugen von Fürstenberg-Meßkirch (Q1169155) | – | Bräutigam (Q854830) |
| 6 | 4 | „Kay: ob. Hoffmeister als Kay. Commissarius“ | somevalue | – | Obersthofmeister (Q2790613) |
| 7 | 6 | „Cardinalis Grimani“ | Vincenzo Grimani (Q1247746) | – | Kardinal (Q45722) |
| 8 | 8 | „Savoyscher Pottschaffter“ | somevalue | – | Botschafter (Q121998) |
| 9 | 9 | „der braut Herr Vatter Ihre fürstl. gnad zu Schwarzenberg“ | Ferdinand zu Schwarzenberg (Q3068696) | 12820 | – |

## Abgeleitet, nicht im Text

- **Jahr 1699.** Der Text nennt nur „10 Februarii“. Abgeleitet aus: Brautvater = Fürst Schwarzenberg; ADB zu Karl Egon von Fürstenberg-Meßkirch („Februar 1699 … vermählt mit Maria Franziska Gräfin von Schwarzenberg“); Grimani Kardinal seit 1697; Blattzahl 550 am Ende von Buch 5 (1692–1699).
- **Braut und Bräutigam.** Im Text ohne Namen; aus dem Brautvater und der ADB-Angabe erschlossen.
- **Nuntius = Andrea Santacroce.** Laut Wikidata Nuntius beim Kaiser Februar 1696 – Januar 1700; im Text nur das Amt.
- **Ort = Palais Schwarzenberg (Neuer Markt), Q2047172.** Der Text sagt nur „in der Braut H. Vatters … behausung“.
- **Rang.** Die Nummern 1–9 der Quelle als Rangfolge gelesen.
- **Gegenüber (`P461`).** Die „9.“ steht in der Zeichnung unter „1.“/„2.“; als Gegenüber ist die Braut eingetragen (näher an der 1). Alle anderen Plätze: `novalue`.
- **`P1932`.** Aus den beiden Bildausschnitten gelesen, nicht aus der OCR-Fassung.

## Uneindeutige Personen

- Platz 6 „Kay: ob. Hoffmeister“: Ferdinand Joseph von Dietrichstein starb am 1. Dezember 1698; Ferdinand Bonaventura von Harrach gilt als Obersthofmeister ab 1699, wird aber im selben Protokoll am 12. Februar noch „alß Obrister Stallmeister“ genannt. Deshalb `somevalue` + Amt.
- Platz 8 „Savoyscher Pottschaffter“: Kandidat Ercole Turinetti de Prié (Q677757), von dem Briefe aus Wien 1691–1700 im Staatsarchiv Turin liegen; auf Wikidata ist das Amt nicht belegt. Deshalb `somevalue` + Amt.

## Noch kein Wikidata-Item

- Platz 3, die kaiserliche Obersthofmeisterin: Person nicht identifiziert, und für das Amt „Obersthofmeisterin“ wurde kein Item gefunden (daher ohne `P39`).

## Offene Fragen

1. Stimmt das Jahr 1699, und ist „550“ die Blattzahl (recto/verso)? Die Datei `data/zeremonialprotokolle.json` fehlt im Skill, daher keine Gegenprüfung über die Bildnummern.
2. Gibt es eine Commons-Datei der Seite? `P18` fehlt im Batch.
3. Ort: Palais am Neuen Markt bestätigen oder `P276` streichen.
4. Der Text enthält zwei weitere Ereignisse, die nicht im Batch sind: das Mahl nach der Copulation am 9. Februar bei Hof (nur Fragment) und die Schlittenfahrt am 12. Februar (Paarliste, keine Tafel).
5. KH-Einträge für Karl Egon von Fürstenberg-Meßkirch und den Obersthofmeister wurden nicht nachgeschlagen (die KH-Suche ist nur per JavaScript erreichbar).
6. Vor dem Lauf prüfen: Es wurde kein bestehendes Ereignis-Item mit Braut, Bräutigam oder Brautvater als `P710` gefunden. Die drei `+`-Zeilen sind nicht idempotent, den Batch also nur einmal ausführen.
