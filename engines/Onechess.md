# Engine: Onechess

Author: Julien Orlandini

Home: https://github.com/ovnice-dev/onechess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.1 | 2026-11-25 | 3052<sub>(+633) | 3349<sub>(+519) | 3465<sub>(+480) |  |
| 1.2 | 2026-11-22 | 2419<sub>(-14) | 2830<sub>(-56) | 2985<sub>(+43) |  |
| 1.0 | 2026-11-15 | 2433 | 2886 | 2942 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.1 | 2026-11-25 | 3174<sub>(+616) | 3436<sub>(+479) | 3479<sub>(+455) |  |
| 1.2 | 2026-11-22 | 2558<sub>(+50) | 2957<sub>(+48) | 3024<sub>(+15) |  |
| 1.0 | 2026-11-15 | 2508 | 2909 | 3009 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-11-15 | 2508 | 2909 | 3009 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Onechess+<version>&body=###%20Engine%20name%0AOnechess%0A%0A###%20Version%0A1.2.1" target="_blank">Submit new version</a>

 Test Conditions:

GUI/CLI: <a href=https://github.com/cutechess/cutechess target="_blank">Cute-Chess</a><br>
Elo Calculation: <a href=https://www.remi-coulom.fr/Bayesian-Elo/ target="_blank">Bayesian-Elo</a><br>
CPU for P1: Intel(R) Core(TM) Ultra 7 265T (1.50 GHz) - P-Core<br>
CPU for E1: Intel(R) Core(TM) Ultra 7 265T (1.50 GHz) - E-Core<br>
CPU for T1: Intel(R) Core(TM) i5-7500T 2.70GHz<br>
Opening book: 8_moves_v3<br>
\* STC: 8.0+0.08s, LTC: 60.0+0.60s, VLTC: 2m24s+1.12s

 Lists:
Ratings: <a href=https://github.com/computer-chess-index/cci/blob/main/lists/CCIRatings.csv target="_blank">Complete list</a>

Generated: 2026-12-06 09:32:33

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "1.2", "1.2.1"]
  y-axis "Elo Rating" 2400 --> 3500
  line "E1: STC (8.0+0.08s)" [2433, 2419, 3052]
  line "E1: LTC (60.0+0.60s)" [2886, 2830, 3349]
  line "E1: VLTC (2m24s+1.12s)" [2942, 2985, 3465]
  line "P1: STC (8.0+0.08s)" [2508, 2558, 3174]
  line "P1: LTC (60.0+0.60s)" [2909, 2957, 3436]
  line "P1: VLTC (2m24s+1.12s)" [3009, 3024, 3479]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3479 | 34 | 228 | 56% | 3432 | 64% |
|  |  | E1 | 3465 | 28 | 358 | 56% | 3411 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3436 | 30 | 292 | 54% | 3394 | 60% |
|  |  | E1 | 3349 | 23 | 572 | 58% | 3279 | 48% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3174 | 30 | 382 | 59% | 3051 | 33% |
|  |  | E1 | 3052 | 24 | 644 | 61% | 2915 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3024 | 48 | 134 | 49% | 3032 | 37% |
|  |  | E1 | 2985 | 38 | 208 | 54% | 2950 | 39% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2957 | 58 | 94 | 50% | 2959 | 32% |
|  |  | E1 | 2830 | 25 | 524 | 57% | 2761 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2558 | 54 | 120 | 51% | 2553 | 20% |
|  |  | E1 | 2419 | 31 | 374 | 57% | 2350 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3009 | 45 | 154 | 50% | 3001 | 40% |
|  |  | E1 | 2942 | 32 | 316 | 46% | 2971 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2909 | 40 | 212 | 49% | 2898 | 31% |
|  |  | E1 | 2886 | 36 | 268 | 51% | 2863 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2508 | 40 | 216 | 48% | 2527 | 21% |
|  |  | E1 | 2433 | 37 | 260 | 50% | 2441 | 19% |