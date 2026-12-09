<!-- copy of 2026-11.md -->
# Prognose der Anlageklassen – Entscheidung 2026-11-30

Erstellt 2026-12-09 · Modell `composite_fed` v1 · Datenstand `2026-12-09T21:29:10Z/a2c7170f49` · gerankt SPY, IEF, GLD, SLV · nur Trend CPER · Cash BIL

## 1 Monat (Hauptprognose) – Status: `signal` (mindestens eine Wahrscheinlichkeit weicht um mehr als die Marge von 50 % ab; beschreibend, kein Verlässlichkeitsmass)

| Rang | Klasse | P(obere Hälfte) | Score | Mittel des Rangs bisher [90-%-KI des Mittels] | Trend |
|---|---|---|---|---|---|
| 1 | SPY | 62 % | +0.84 | +0.09 % [-0.36, +0.76] | auf ▲ (+0.4 % zum 10M-Schnitt) |
| 2 | IEF | 50 % | +0.52 | +0.12 % [-0.37, +0.41] | ab ▼ (-0.6 % zum 10M-Schnitt) |
| 3 | GLD | 52 % | -0.18 | +0.43 % [+0.13, +0.95] | ab ▼ (-16.4 % zum 10M-Schnitt) |
| 4 | SLV | 35 % | -1.19 | -0.64 % [-1.30, -0.14] | ab ▼ (-34.5 % zum 10M-Schnitt) |

Nur Trend (beschreibend, kein belegter Prognosevorteil – P5):

| Klasse | Trend |
|---|---|
| CPER | ab ▼ (-12.2 % zum 10M-Schnitt) |

Lesart: P(obere Hälfte) = Wahrscheinlichkeit, dass die Klasse über den Horizont zu den besseren zwei der vier gehört (kalibriert auf der Geschichte bis zum Entscheidungsdatum). Rangfolge = Komposit von Runde 1 plus Fed-Kategorie (Zinsentscheide, realer Leitzins, Inflation, Arbeitsmarkt, Zinskurve; ADR 063); in Runde 5 **nicht belegt** – in-sample 1978–2018 schlechter als das Komposit allein (Δ IC −0.058 [−0.108, −0.006], `output/forecast_fed/ROUND5.md`, ADR 064); zweite Liveprognose neben Runde 1; ob sie live hält, zeigt allein die Bilanz unten. „Mittel des Rangs bisher“ = mittlere relative Rendite, die dieser Rang in den bis dahin bekannten Monaten erzielte, mit dem Block-Bootstrap-Intervall dieses Mittels – kein Vorhersageintervall für den kommenden Monat, dessen Streuung um ein Vielfaches grösser ist.

## 3 Monate (Nebenauswertung) – Status `signal`

| Rang | Klasse | P(obere Hälfte) | Score | Mittel des Rangs bisher [90-%-KI des Mittels] | Trend |
|---|---|---|---|---|---|
| 1 | SPY | 65 % | +0.84 | +0.16 % [-0.96, +1.56] | auf ▲ (+0.4 % zum 10M-Schnitt) |
| 2 | IEF | 42 % | +0.52 | +0.86 % [-0.34, +2.29] | ab ▼ (-0.6 % zum 10M-Schnitt) |
| 3 | GLD | 54 % | -0.18 | +1.31 % [+0.42, +2.48] | ab ▼ (-16.4 % zum 10M-Schnitt) |
| 4 | SLV | 39 % | -1.19 | -2.34 % [-4.16, -1.16] | ab ▼ (-34.5 % zum 10M-Schnitt) |

## 6 Monate (Nebenauswertung) – Status `signal`

| Rang | Klasse | P(obere Hälfte) | Score | Mittel des Rangs bisher [90-%-KI des Mittels] | Trend |
|---|---|---|---|---|---|
| 1 | SPY | 66 % | +0.84 | +0.70 % [-1.29, +2.44] | auf ▲ (+0.4 % zum 10M-Schnitt) |
| 2 | IEF | 37 % | +0.52 | +1.94 % [+0.25, +4.24] | ab ▼ (-0.6 % zum 10M-Schnitt) |
| 3 | GLD | 60 % | -0.18 | +2.03 % [+0.78, +3.42] | ab ▼ (-16.4 % zum 10M-Schnitt) |
| 4 | SLV | 36 % | -1.19 | -4.67 % [-7.60, -2.35] | ab ▼ (-34.5 % zum 10M-Schnitt) |

## Bilanz bisher (abgerechnete Prognosen)

| Horizont | abgerechnet | Rang-IC (Mittel) | IC > 0 | Rang 1 schlägt letzten | Brier (Modell / 0.5) | Vormonatsrang-IC |
|---|---|---|---|---|---|---|
| 1 M | 1 | +0.800 | 100 % | 100 % | 0.2225 / 0.2500 | +1.000 |
| 3 M | 0 | – | – | – | – | – |
| 6 M | 0 | – | – | – | – | – |

Nicht in der Bilanz (nachgeholt, ADR 050 – mehr als die erlaubte Frist nach dem Entscheidungsdatum geschrieben): 1 M: 1

Trend-Klassen (1 M, Anteil der Monate, in denen die eigene Rendite das Vorzeichen des Trends hatte): CPER 0 % (1)

## Letztes Ergebnis

Prognose vom 2026-10-31 (1 M), abgerechnet per 2026-11-30:

| Klasse | prognostizierter Rang | P(obere Hälfte) | realisierte relative Rendite | realisierter Rang | obere Hälfte |
|---|---|---|---|---|---|
| IEF | 2 | 46 % | +5.81 % | 1 | ja |
| SPY | 1 | 60 % | +2.60 % | 2 | ja |
| GLD | 3 | 55 % | -1.03 % | 3 | nein |
| SLV | 4 | 39 % | -7.39 % | 4 | nein |

Rang-IC +0.80; Rang 1 schlug den letzten; Brier 0.2225 (0.5: 0.2500); Vormonatsrang-IC +1.00; Trend: CPER falsch.

Journal: `journal/forecast/forecasts.jsonl` und `outcomes.jsonl` (append-only, Hash-Kette; `rotationlab forecast verify`; die Kette erkennt Änderungen im Innern der Datei, eine Kürzung am Ende nur gegen den Anker aus dem Actions-Log).
