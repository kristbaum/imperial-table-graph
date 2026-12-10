# QuickStatements-Bericht: Hochzeit Leopolds I. mit Claudia Felicitas, kaiserliche Tafel (Graz, 15.10.1673)

Quelle: Zeremonialprotokoll 2 (Q141775829), S. 1706–1712; Tafelriss S. 1710.
**Das Ereignis existiert bereits: Q141775864**, mit allen zehn Plätzen, Rängen, Nachbarn und Belegen (P7416 „1710“). Deshalb kein CREATE, sondern ein Update-Batch.
Batch: `…_update.qs`, 16 Befehle (8 Entfernungen, 8 Neuanlagen). URL in `…_update.qs.url`.

## Was der Batch ändert
1. **Platz 8** „Spanischer Pottschaffter“: bisher unbenannt, neu Paolo Spinola, 3. Marqués de los Balbases (Q3894495). Wikidata führt ihn als spanischen Botschafter in Österreich (Q110693217, ohne Daten); die Amtszeit 1673 stammt aus der Literatur, der Text nennt keinen Namen.
2. **Platz 2** (Hoyos) und **Platz 6** (Mollart): Amt Kämmerer (Q264323) ergänzt; der Text nennt beide „Kayl. Camerer“.
3. Nachbar- und Gegenüber-Angaben, die auf Platz 8 zeigen (Plätze 2, 7, 9), auf Q3894495 umgestellt.

Unbenannte Aussagen lassen sich in QuickStatements nicht einzeln ansprechen. Der Batch entfernt deshalb alle sieben unbenannten P710-Aussagen und die des Nuntius und legt acht Aussagen neu an. Leopold I. und Claudia Felicitas bleiben unberührt.
**Nur einmal ausführen** (die `+`-Zeilen sind nicht idempotent). Danach prüfen: genau 10 P710-Aussagen, je ein P1545 von 1 bis 10.
Alternative ohne Batch: die drei Änderungen von Hand auf Q141775864 eintragen.

## Tafel (Stand nach dem Batch)
Sitzzählung wie auf dem Item: linke Längsseite von unten nach oben, Kopfende, rechte Längsseite hinab.

| Platz | Rang | Genannt als | Item | KH | Rolle / Amt |
|---|---|---|---|---|---|
| 1 | 9 | „Vorschneider Frhl. von Hainrichsberg“ | somevalue | – | Truchsess |
| 2 | 8 | „Vorschneider Frh. Hoyos“ | somevalue | s. u. | Kämmerer (neu) |
| 3 | 3 | „Erzherzogin“ | somevalue | – | – |
| 4 | 1 | „Kayser“ | Leopold I. (Q150494) | – | Bräutigam |
| 5 | 2 | „Kayserin“ | Claudia Felicitas (Q93541) | – | Braut |
| 6 | 7 | „Vorschneider Graf von Mollart“ | somevalue | s. u. | Kämmerer (neu) |
| 7 | 4 | „Nuntius Apostolicus“ | Mario Alberizzi (Q3293329) | – | Nuntius beim Kaiser (Q110602629), 1671–1675 |
| 8 | 5 | „Spanischer Pottschaffter“ | Paolo Spinola (Q3894495) (neu) | – | Botschafter Spaniens (Q6348379) |
| 9 | 6 | „Wenedischer Pottschaffter“ | somevalue | – | venezianischer Gesandter |
| 10 | 10 | „Vorschneider Frh. von Pranckh“ | somevalue | – | Truchsess |

Gegenüber (wie auf dem Item): 1 ↔ 10, 2 ↔ 8, 3 ↔ 6.

## Mehrdeutige Personen (bleiben somevalue)
- **Platz 2, Frh. Hoyos, Kämmerer**: Johann Balthasar Hoyos (Q99229524, 1626–1681, KH 10607, Kämmerer) oder Leopold Karl von Hoyos (Q94622982, 1657–1699, KH 15085, 1673 erst 16). Franz Karl (Q136640897, *1666) scheidet aus.
- **Platz 3, Erzherzogin**: Anna de’ Medici (Q45391), Brautmutter, dazu passt ihr Obersthofmeister „Graf Ferrari“; oder Maria Anna Josepha (Q112088), Schwester des Kaisers; kaum Maria Antonia (Q234379, 4 Jahre).
- **Platz 6, „der ältere Graf von Mollart“**: Kandidat Ferdinand Ernst Mollard (1648–1716, KH 13156), hat auf Wikidata kein Item mit dieser KH-ID. Franz Ernst Mollart (Q20734948) starb 1670.

## Noch kein Wikidata-Item
- Venezianischer Botschafter 1673: kein Inhaber von Q110620657 mit passenden Daten auf Wikidata.
- Frh. von Heinrichsberg, Frh. von Pranckh (Truchsessen): kein Item, kein KH-Treffer über Wikidata.

## Nicht geprüft
- Kaiser und Höfe selbst war aus dieser Sitzung nicht abrufbar; KH-Angaben stammen nur aus P1818 auf Wikidata. Neue Personen-Items (Mollard) habe ich deshalb nicht angelegt.
- Ob QuickStatements 3.0 `-Q… P710 somevalue` siebenmal hintereinander sauber abarbeitet, bitte am Ergebnis kontrollieren.

## Offene Fragen
1. Wer ist die Erzherzogin? Welcher Hoyos?
2. Soll der Ort von Graz (Q13298) auf die Grazer Burg (Q874547) verfeinert werden? Der Text nennt „Ritterstuben“ und „Schloß“.
3. P1343 hat „1706-1710“; der Bericht läuft bis S. 1712 (Freitafeln).
4. Commons-Datei des Risses für P18?
