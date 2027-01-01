<!-- copy of 2026-12.md -->
# Prognose der Anlageklassen – Entscheidung 2026-12-31

Erstellt 2027-01-01 · Modell `composite` v1 · Datenstand `2027-01-01T15:13:49Z/36d21274fc` · gerankt SPY, IEF, GLD, SLV · nur Trend CPER · Cash BIL

## 1 Monat (Hauptprognose) – Status: `signal` (mindestens eine Wahrscheinlichkeit weicht um mehr als die Marge von 50 % ab; beschreibend, kein Verlässlichkeitsmass)

| Rang | Klasse | P(obere Hälfte) | Score | Mittel des Rangs bisher [90-%-KI des Mittels] | Trend | Gewicht (Paper-Regel) |
|---|---|---|---|---|---|---|
| 1 | SPY | 58 % | +0.77 | +0.09 % [-0.40, +0.68] | ab ▼ (-1.2 % zum 10M-Schnitt) | 0 % |
| 2 | IEF | 50 % | +0.76 | +0.13 % [-0.27, +0.45] | ab ▼ (-1.6 % zum 10M-Schnitt) | 0 % |
| 3 | GLD | 50 % | -0.30 | -0.08 % [-0.42, +0.37] | ab ▼ (-14.3 % zum 10M-Schnitt) | 0 % |
| 4 | SLV | 42 % | -1.23 | -0.14 % [-0.50, +0.14] | ab ▼ (-30.2 % zum 10M-Schnitt) | 0 % |
| – | Cash | | | | | 100 % |

Nur Trend (beschreibend, kein belegter Prognosevorteil – P5):

| Klasse | Trend |
|---|---|
| CPER | ab ▼ (-4.4 % zum 10M-Schnitt) |

Lesart: P(obere Hälfte) = Wahrscheinlichkeit, dass die Klasse über den Horizont zu den besseren zwei der vier gehört (kalibriert auf der Geschichte bis zum Entscheidungsdatum). Die Rangfolge ist der im Backtest geprüfte Teil (`output/forecast/EVALUATION.md`, in-sample 1973–2018); im Pseudo-Holdout 2019–2025 hat sie sich **nicht** repliziert (`output/forecast/HOLDOUT.md`); ob sie live hält, zeigt allein die Bilanz unten. „Mittel des Rangs bisher“ = mittlere relative Rendite, die dieser Rang in den bis dahin bekannten Monaten erzielte, mit dem Block-Bootstrap-Intervall dieses Mittels – kein Vorhersageintervall für den kommenden Monat, dessen Streuung um ein Vielfaches grösser ist.

## 3 Monate (Nebenauswertung) – Status `signal`

| Rang | Klasse | P(obere Hälfte) | Score | Mittel des Rangs bisher [90-%-KI des Mittels] | Trend |
|---|---|---|---|---|---|
| 1 | SPY | 58 % | +0.77 | +0.65 % [-0.68, +2.19] | ab ▼ (-1.2 % zum 10M-Schnitt) |
| 2 | IEF | 39 % | +0.76 | -0.21 % [-1.00, +0.33] | ab ▼ (-1.6 % zum 10M-Schnitt) |
| 3 | GLD | 52 % | -0.30 | -0.66 % [-1.66, +0.16] | ab ▼ (-14.3 % zum 10M-Schnitt) |
| 4 | SLV | 51 % | -1.23 | +0.22 % [-0.81, +1.55] | ab ▼ (-30.2 % zum 10M-Schnitt) |

## 6 Monate (Nebenauswertung) – Status `signal`

| Rang | Klasse | P(obere Hälfte) | Score | Mittel des Rangs bisher [90-%-KI des Mittels] | Trend |
|---|---|---|---|---|---|
| 1 | SPY | 61 % | +0.77 | +0.26 % [-1.89, +2.99] | ab ▼ (-1.2 % zum 10M-Schnitt) |
| 2 | IEF | 42 % | +0.76 | +0.61 % [-0.81, +2.39] | ab ▼ (-1.6 % zum 10M-Schnitt) |
| 3 | GLD | 53 % | -0.30 | -0.19 % [-2.02, +1.41] | ab ▼ (-14.3 % zum 10M-Schnitt) |
| 4 | SLV | 44 % | -1.23 | -0.68 % [-2.94, +1.06] | ab ▼ (-30.2 % zum 10M-Schnitt) |

## Bilanz bisher (abgerechnete Prognosen)

| Horizont | abgerechnet | Rang-IC (Mittel) | IC > 0 | Rang 1 schlägt letzten | Brier (Modell / 0.5) | Vormonatsrang-IC |
|---|---|---|---|---|---|---|
| 1 M | 2 | +0.400 | 50 % | 50 % | 0.2281 / 0.2500 | +0.900 |
| 3 M | 0 | – | – | – | – | – |
| 6 M | 0 | – | – | – | – | – |

Nicht in der Bilanz (nachgeholt, ADR 050 – mehr als die erlaubte Frist nach dem Entscheidungsdatum geschrieben): 1 M: 1, 3 M: 1

Paper-Regel (ADR 048; Monatsende zu Monatsende, vor Kosten; historisch **nicht belegt** gegen Equal Weight, `output/forecast/PORTFOLIO.md`, im Pseudo-Holdout 2019–2025 dahinter, `HOLDOUT.md`): 2 Monate, kumuliert Regel -1.65 % gegen Equal Weight -7.04 %; mittlere Monatsdifferenz 2.74 %.

Trend-Klassen (1 M, Anteil der Monate, in denen die eigene Rendite das Vorzeichen des Trends hatte): CPER 0 % (2)

## Letztes Ergebnis

Prognose vom 2026-11-30 (1 M), abgerechnet per 2026-12-31:

| Klasse | prognostizierter Rang | P(obere Hälfte) | realisierte relative Rendite | realisierter Rang | obere Hälfte |
|---|---|---|---|---|---|
| SPY | 1 | 58 % | +0.53 % | 1 | ja |
| IEF | 2 | 49 % | +0.01 % | 2 | ja |
| GLD | 3 | 50 % | -0.07 % | 3 | nein |
| SLV | 4 | 43 % | -0.47 % | 4 | nein |

Rang-IC +1.00; Rang 1 schlug den letzten; Brier 0.2218 (0.5: 0.2500); Vormonatsrang-IC +0.80; Trend: CPER falsch; Paper-Regel -0.30 % gegen Equal Weight -1.51 %.

Journal: `journal/forecast/forecasts.jsonl` und `outcomes.jsonl` (append-only, Hash-Kette; `rotationlab forecast verify`; die Kette erkennt Änderungen im Innern der Datei, eine Kürzung am Ende nur gegen den Anker aus dem Actions-Log).
