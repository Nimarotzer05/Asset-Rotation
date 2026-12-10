<!-- copy of 2026-11.md -->
# Prognose der Anlageklassen – Entscheidung 2026-11-30

Erstellt 2026-12-10 · Modell `composite` v1 · Datenstand `2026-12-10T23:17:07Z/e83a0827b4` · gerankt SPY, IEF, GLD, SLV · nur Trend CPER · Cash BIL

## 1 Monat (Hauptprognose) – Status: `signal` (mindestens eine Wahrscheinlichkeit weicht um mehr als die Marge von 50 % ab; beschreibend, kein Verlässlichkeitsmass)

| Rang | Klasse | P(obere Hälfte) | Score | Mittel des Rangs bisher [90-%-KI des Mittels] | Trend | Gewicht (Paper-Regel) |
|---|---|---|---|---|---|---|
| 1 | SPY | 58 % | +0.95 | +0.09 % [-0.41, +0.67] | auf ▲ (+0.4 % zum 10M-Schnitt) | 50 % |
| 2 | IEF | 49 % | +0.38 | +0.13 % [-0.28, +0.46] | ab ▼ (-0.6 % zum 10M-Schnitt) | 0 % |
| 3 | GLD | 50 % | -0.38 | -0.08 % [-0.42, +0.37] | ab ▼ (-16.4 % zum 10M-Schnitt) | 0 % |
| 4 | SLV | 43 % | -0.95 | -0.14 % [-0.49, +0.14] | ab ▼ (-34.5 % zum 10M-Schnitt) | 0 % |
| – | Cash | | | | | 50 % |

Nur Trend (beschreibend, kein belegter Prognosevorteil – P5):

| Klasse | Trend |
|---|---|
| CPER | ab ▼ (-12.2 % zum 10M-Schnitt) |

Lesart: P(obere Hälfte) = Wahrscheinlichkeit, dass die Klasse über den Horizont zu den besseren zwei der vier gehört (kalibriert auf der Geschichte bis zum Entscheidungsdatum). Die Rangfolge ist der im Backtest geprüfte Teil (`output/forecast/EVALUATION.md`, in-sample 1973–2018); im Pseudo-Holdout 2019–2025 hat sie sich **nicht** repliziert (`output/forecast/HOLDOUT.md`); ob sie live hält, zeigt allein die Bilanz unten. „Mittel des Rangs bisher“ = mittlere relative Rendite, die dieser Rang in den bis dahin bekannten Monaten erzielte, mit dem Block-Bootstrap-Intervall dieses Mittels – kein Vorhersageintervall für den kommenden Monat, dessen Streuung um ein Vielfaches grösser ist.

## 3 Monate (Nebenauswertung) – Status `signal`

| Rang | Klasse | P(obere Hälfte) | Score | Mittel des Rangs bisher [90-%-KI des Mittels] | Trend |
|---|---|---|---|---|---|
| 1 | SPY | 57 % | +0.95 | +0.62 % [-0.67, +2.17] | auf ▲ (+0.4 % zum 10M-Schnitt) |
| 2 | IEF | 40 % | +0.38 | -0.27 % [-1.02, +0.34] | ab ▼ (-0.6 % zum 10M-Schnitt) |
| 3 | GLD | 53 % | -0.38 | -0.66 % [-1.65, +0.18] | ab ▼ (-16.4 % zum 10M-Schnitt) |
| 4 | SLV | 51 % | -0.95 | +0.30 % [-0.81, +1.55] | ab ▼ (-34.5 % zum 10M-Schnitt) |

## 6 Monate (Nebenauswertung) – Status `signal`

| Rang | Klasse | P(obere Hälfte) | Score | Mittel des Rangs bisher [90-%-KI des Mittels] | Trend |
|---|---|---|---|---|---|
| 1 | SPY | 61 % | +0.95 | +0.33 % [-1.88, +2.94] | auf ▲ (+0.4 % zum 10M-Schnitt) |
| 2 | IEF | 41 % | +0.38 | +0.58 % [-0.84, +2.31] | ab ▼ (-0.6 % zum 10M-Schnitt) |
| 3 | GLD | 53 % | -0.38 | -0.22 % [-1.97, +1.42] | ab ▼ (-16.4 % zum 10M-Schnitt) |
| 4 | SLV | 45 % | -0.95 | -0.69 % [-2.94, +1.03] | ab ▼ (-34.5 % zum 10M-Schnitt) |

## Bilanz bisher (abgerechnete Prognosen)

| Horizont | abgerechnet | Rang-IC (Mittel) | IC > 0 | Rang 1 schlägt letzten | Brier (Modell / 0.5) | Vormonatsrang-IC |
|---|---|---|---|---|---|---|
| 1 M | 1 | -0.200 | 0 % | 0 % | 0.2343 / 0.2500 | +1.000 |
| 3 M | 0 | – | – | – | – | – |
| 6 M | 0 | – | – | – | – | – |

Nicht in der Bilanz (nachgeholt, ADR 050 – mehr als die erlaubte Frist nach dem Entscheidungsdatum geschrieben): 1 M: 1

Paper-Regel (ADR 048; Monatsende zu Monatsende, vor Kosten; historisch **nicht belegt** gegen Equal Weight, `output/forecast/PORTFOLIO.md`, im Pseudo-Holdout 2019–2025 dahinter, `HOLDOUT.md`): 1 Monate, kumuliert Regel -1.36 % gegen Equal Weight -5.62 %; mittlere Monatsdifferenz 4.26 %.

Trend-Klassen (1 M, Anteil der Monate, in denen die eigene Rendite das Vorzeichen des Trends hatte): CPER 0 % (1)

## Letztes Ergebnis

Prognose vom 2026-10-31 (1 M), abgerechnet per 2026-11-30:

| Klasse | prognostizierter Rang | P(obere Hälfte) | realisierte relative Rendite | realisierter Rang | obere Hälfte |
|---|---|---|---|---|---|
| IEF | 4 | 47 % | +5.81 % | 1 | ja |
| SPY | 1 | 57 % | +2.60 % | 2 | ja |
| GLD | 2 | 51 % | -1.03 % | 3 | nein |
| SLV | 3 | 45 % | -7.39 % | 4 | nein |

Rang-IC -0.20; Rang 1 schlug den letzten nicht; Brier 0.2343 (0.5: 0.2500); Vormonatsrang-IC +1.00; Trend: CPER falsch; Paper-Regel -1.36 % gegen Equal Weight -5.62 %.

Journal: `journal/forecast/forecasts.jsonl` und `outcomes.jsonl` (append-only, Hash-Kette; `rotationlab forecast verify`; die Kette erkennt Änderungen im Innern der Datei, eine Kürzung am Ende nur gegen den Anker aus dem Actions-Log).
