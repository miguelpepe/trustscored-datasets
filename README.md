# TrustScored · Datensatzübersicht

| Datensatz | Welches Problem deckt er ab? |
|---|---|
| ViClaim | Prüfwürdige Aussagen und Meinungen in Kurzvideos erkennen |
| AVeriTeC | Belege recherchieren und Behauptungen überprüfen |
| ClaimDecomp | Komplexe Aussagen in explizite und implizite Teilfragen zerlegen |
| QuanTemp | Zahlen, Vergleiche und Zeitbezüge überprüfen |
| CONFACT | Behauptungen anhand widersprüchlicher Quellen prüfen |

Die fünf CSVs in `data/` enthalten alle Zeilen der vorbereiteten Claim-Dateien. Das Notebook lädt sie lokal mit `pd.read_csv`. `split` bzw. `variant` erhält die Aufteilung; verschachtelte Annotationen und Belege stehen vollständig als JSON-Text in CSV-Zellen. Fehlende Werte bleiben leer.

## ViClaim

- Video-IDs, Satzzeiten und drei numerische Annotationen für Prüfwürdigkeit und Meinung; 17.338 Zeilen, DE/EN/ES.
- Satztexte sind nicht enthalten. Sie lassen sich durch Herunterladen der verfügbaren Videos und Speech-to-Text anhand der Zeitstempel rekonstruieren. Dieser Schritt ist im Notebook noch nicht umgesetzt.
- [Originalquelle](https://github.com/pgied/viclaim_stt), MIT im Repository; README nennt Forschung/Lehre, separate Daten-/Videorechte unklar.

Beispielzeile (Auszug):

| clip_id | Start / Ende (ms) | Sprache |
| --- | --- | --- |
| qDhk2_p6x90 | 160 / 10142 | en |

## AVeriTeC

- Claim und Kontext als Eingabe; Urteil, Begründung und annotierte Fragen/Antworten als Referenzen.
- EN; 3.068 Train, 500 Dev, 2.215 öffentliche Test-Claims. **Test ohne Referenzurteile.** Fragen und Begründungen verraten bereits die Lösung.
- [Originalquelle](https://fever.ai/dataset/averitec.html), CC BY-NC 4.0.

Beispielzeile (Auszug):

| claim | label |
| --- | --- |
| In a letter to Steve Jobs, Sean Connery refused to appear in an apple commercial. | Refuted |

## ClaimDecomp

- Claim als Eingabe; menschliche Teilfragen und Antworten in `annotations` als Referenzen.
- EN; 800 Train, 200 Dev, 200 Test aus der ergänzten Autorenveröffentlichung. Erzeugte `summary`/`qg-output` sind keine menschlichen Referenzen.
- [Originalprojekt](https://github.com/jifan-chen/subquestions-for-fact-checking), [verwendete Autorenveröffentlichung](https://github.com/jifan-chen/Fact-checking-via-Raw-Evidence). Originaldaten: CC BY-SA 4.0 laut [Paper, Anhang J.5](https://aclanthology.org/2022.emnlp-main.229.pdf); Zusatzfelder ohne separate Lizenzangabe.

Beispielzeile (Auszug; eine menschliche Teilfrage):

| claim | reference_question_example |
| --- | --- |
| With voting by mail, “you get thousands and thousands of people sitting in somebody's living room, signing ballots all over the place.” | Is voting fraud widespread in the US? |

## QuanTemp

- Numerische Claims mit Taxonomie und Referenzurteilen; Zahlen, Vergleiche und Zeitangaben.
- EN; 9.935 Train, 3.084 Val, 2.495 Test. **`doc` ist bereits der Faktencheck**, keine neutrale Eingabe; `crawled_date` ist kein gesichertes Claim-Datum.
- [Originalquelle](https://github.com/factiverse/QuanTemp), CC BY-NC 4.0.

Beispielzeile (Auszug):

| claim | label | taxonomy_label |
| --- | --- | --- |
| Amit Shah said Narendra Modi sleeps for 24 hours for the welfare of the poor. | False | interval |

## CONFACT

- Claim und widersprüchliche Belegtexte als Eingaben; Urteil als Referenz.
- EN; 287 HumC und 611 ModC, Varianten getrennt halten. Original-Pickles sind bereits in CSV umgewandelt; Belegtexte in `evidence_url` bleiben vollständig.
- [Originalquelle](https://github.com/zoeyyes/CONFACT), keine Lizenz im Repository angegeben.

Beispielzeile (Auszug):

| claim | label |
| --- | --- |
| Nigeria has an estimated physician-patient ratio of one doctor to every 4,000 to 5,000 patients. | Supported |

Start: `python3 -m pip install -r requirements.txt`.