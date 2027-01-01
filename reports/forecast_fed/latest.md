<!-- copy of 2026-12.md -->
# Prognose der Anlageklassen – Entscheidung 2026-12-31

Erstellt 2027-01-01 · Modell `composite_fed` v1 · Datenstand `2027-01-01T15:13:49Z/36d21274fc` · gerankt SPY, IEF, GLD, SLV · nur Trend CPER · Cash BIL

## 1 Monat (Hauptprognose) – Status: `signal` (mindestens eine Wahrscheinlichkeit weicht um mehr als die Marge von 50 % ab; beschreibend, kein Verlässlichkeitsmass)

| Rang | Klasse | P(obere Hälfte) | Score | Mittel des Rangs bisher [90-%-KI des Mittels] | Trend |
|---|---|---|---|---|---|
| 1 | SPY | 63 % | +0.80 | +0.09 % [-0.38, +0.74] | ab ▼ (-1.2 % zum 10M-Schnitt) |
| 2 | IEF | 53 % | +0.68 | +0.12 % [-0.36, +0.43] | ab ▼ (-1.6 % zum 10M-Schnitt) |
| 3 | GLD | 52 % | -0.17 | +0.43 % [+0.12, +0.95] | ab ▼ (-14.3 % zum 10M-Schnitt) |
| 4 | SLV | 33 % | -1.31 | -0.64 % [-1.31, -0.14] | ab ▼ (-30.2 % zum 10M-Schnitt) |

Nur Trend (beschreibend, kein belegter Prognosevorteil – P5):

| Klasse | Trend |
|---|---|
| CPER | ab ▼ (-4.4 % zum 10M-Schnitt) |

Lesart: P(obere Hälfte) = Wahrscheinlichkeit, dass die Klasse über den Horizont zu den besseren zwei der vier gehört (kalibriert auf der Geschichte bis zum Entscheidungsdatum). Rangfolge = Komposit von Runde 1 plus Fed-Kategorie (Zinsentscheide, realer Leitzins, Inflation, Arbeitsmarkt, Zinskurve; ADR 063); in Runde 5 **nicht belegt** – in-sample 1978–2018 schlechter als das Komposit allein (Δ IC −0.058 [−0.108, −0.006], `output/forecast_fed/ROUND5.md`, ADR 064); zweite Liveprognose neben Runde 1; ob sie live hält, zeigt allein die Bilanz unten. „Mittel des Rangs bisher“ = mittlere relative Rendite, die dieser Rang in den bis dahin bekannten Monaten erzielte, mit dem Block-Bootstrap-Intervall dieses Mittels – kein Vorhersageintervall für den kommenden Monat, dessen Streuung um ein Vielfaches grösser ist.

## 3 Monate (Nebenauswertung) – Status `signal`

| Rang | Klasse | P(obere Hälfte) | Score | Mittel des Rangs bisher [90-%-KI des Mittels] | Trend |
|---|---|---|---|---|---|
| 1 | SPY | 65 % | +0.80 | +0.02 % [-0.98, +1.56] | ab ▼ (-1.2 % zum 10M-Schnitt) |
| 2 | IEF | 43 % | +0.68 | +0.91 % [-0.31, +2.39] | ab ▼ (-1.6 % zum 10M-Schnitt) |
| 3 | GLD | 53 % | -0.17 | +1.29 % [+0.39, +2.44] | ab ▼ (-14.3 % zum 10M-Schnitt) |
| 4 | SLV | 39 % | -1.31 | -2.21 % [-4.14, -1.13] | ab ▼ (-30.2 % zum 10M-Schnitt) |

## 6 Monate (Nebenauswertung) – Status `signal`

| Rang | Klasse | P(obere Hälfte) | Score | Mittel des Rangs bisher [90-%-KI des Mittels] | Trend |
|---|---|---|---|---|---|
| 1 | SPY | 67 % | +0.80 | +0.77 % [-1.31, +2.43] | ab ▼ (-1.2 % zum 10M-Schnitt) |
| 2 | IEF | 39 % | +0.68 | +1.99 % [+0.23, +4.26] | ab ▼ (-1.6 % zum 10M-Schnitt) |
| 3 | GLD | 59 % | -0.17 | +2.02 % [+0.80, +3.66] | ab ▼ (-14.3 % zum 10M-Schnitt) |
| 4 | SLV | 34 % | -1.31 | -4.78 % [-7.70, -2.40] | ab ▼ (-30.2 % zum 10M-Schnitt) |

## Bilanz bisher (abgerechnete Prognosen)

| Horizont | abgerechnet | Rang-IC (Mittel) | IC > 0 | Rang 1 schlägt letzten | Brier (Modell / 0.5) | Vormonatsrang-IC |
|---|---|---|---|---|---|---|
| 1 M | 2 | +0.900 | 100 % | 100 % | 0.2090 / 0.2500 | +0.900 |
| 3 M | 0 | – | – | – | – | – |
| 6 M | 0 | – | – | – | – | – |

Nicht in der Bilanz (nachgeholt, ADR 050 – mehr als die erlaubte Frist nach dem Entscheidungsdatum geschrieben): 1 M: 1, 3 M: 1

Trend-Klassen (1 M, Anteil der Monate, in denen die eigene Rendite das Vorzeichen des Trends hatte): CPER 0 % (2)

## Letztes Ergebnis

Prognose vom 2026-11-30 (1 M), abgerechnet per 2026-12-31:

| Klasse | prognostizierter Rang | P(obere Hälfte) | realisierte relative Rendite | realisierter Rang | obere Hälfte |
|---|---|---|---|---|---|
| SPY | 1 | 62 % | +0.53 % | 1 | ja |
| IEF | 2 | 50 % | +0.01 % | 2 | ja |
| GLD | 3 | 52 % | -0.07 % | 3 | nein |
| SLV | 4 | 35 % | -0.47 % | 4 | nein |

Rang-IC +1.00; Rang 1 schlug den letzten; Brier 0.1955 (0.5: 0.2500); Vormonatsrang-IC +0.80; Trend: CPER falsch.

Journal: `journal/forecast/forecasts.jsonl` und `outcomes.jsonl` (append-only, Hash-Kette; `rotationlab forecast verify`; die Kette erkennt Änderungen im Innern der Datei, eine Kürzung am Ende nur gegen den Anker aus dem Actions-Log).
