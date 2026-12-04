# Engine: Onechess

Author: Julien Orlandini

Home: https://github.com/ovnice-dev/onechess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.1 | 2026-11-25 | 3093<sub>(+627) | 3397<sub>(+520) | 3513<sub>(+485) |  |
| 1.2 | 2026-11-22 | 2466<sub>(-13) | 2877<sub>(-57) | 3028<sub>(+40) |  |
| 1.0 | 2026-11-15 | 2479 | 2934 | 2988 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.2.1 | 2026-11-25 | 3170<sub>(+608) | 3440<sub>(+489) | 3482<sub>(+469) |  |
| 1.2 | 2026-11-22 | 2562<sub>(+51) | 2951<sub>(+40) | 3013<sub>(+2) |  |
| 1.0 | 2026-11-15 | 2511 | 2911 | 3011 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-11-15 | 2511 | 2911 | 3011 |  |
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

Generated: 2026-12-04 05:41:15

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "1.2", "1.2.1"]
  y-axis "Elo Rating" 2400 --> 3600
  line "E1: STC (8.0+0.08s)" [2479, 2466, 3093]
  line "E1: LTC (60.0+0.60s)" [2934, 2877, 3397]
  line "E1: VLTC (2m24s+1.12s)" [2988, 3028, 3513]
  line "P1: STC (8.0+0.08s)" [2511, 2562, 3170]
  line "P1: LTC (60.0+0.60s)" [2911, 2951, 3440]
  line "P1: VLTC (2m24s+1.12s)" [3011, 3013, 3482]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3482 | 34 | 224 | 56% | 3434 | 63% |
|  |  | E1 | 3513 | 28 | 354 | 56% | 3459 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3440 | 31 | 280 | 55% | 3395 | 60% |
|  |  | E1 | 3397 | 23 | 568 | 57% | 3326 | 48% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3170 | 31 | 370 | 59% | 3051 | 33% |
|  |  | E1 | 3093 | 25 | 604 | 61% | 2951 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3013 | 49 | 130 | 47% | 3035 | 38% |
|  |  | E1 | 3028 | 41 | 184 | 54% | 2992 | 38% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2877 | 25 | 524 | 57% | 2808 | 30% |
|  |  | P1 | 2951 | 62 | 82 | 49% | 2963 | 32% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2466 | 31 | 374 | 57% | 2396 | 24% |
|  |  | P1 | 2562 | 54 | 120 | 51% | 2556 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3011 | 45 | 154 | 50% | 3002 | 40% |
|  |  | E1 | 2988 | 32 | 316 | 46% | 3019 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2911 | 40 | 212 | 49% | 2901 | 31% |
|  |  | E1 | 2934 | 36 | 268 | 51% | 2911 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2511 | 40 | 216 | 48% | 2530 | 21% |
|  |  | E1 | 2479 | 37 | 260 | 50% | 2487 | 19% |