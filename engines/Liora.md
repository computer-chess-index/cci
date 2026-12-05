# Engine: Liora

Author: Louis Simonet

Home: https://github.com/LFM57/liora-chess-engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.13 | 2026-11-19 | 2037<sub>(-34) | 2384<sub>(+36) | 2495<sub>(+85) |  |
| 11.0 | 2026-10-29 | 2071 | 2348 | 2410 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.13 | 2026-11-19 | 2194<sub>(+87) | 2406<sub>(+75) | 2498<sub>(+27) |  |
| 11.0 | 2026-10-29 | 2107 | 2331 | 2471 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.0 | 2026-10-29 | 2107 | 2331 | 2471 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Liora+<version>&body=###%20Engine%20name%0ALiora%0A%0A###%20Version%0A11.13" target="_blank">Submit new version</a>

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

Generated: 2026-12-05 05:40:10

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["11.0", "11.13"]
  y-axis "Elo Rating" 2000 --> 2500
  line "E1: STC (8.0+0.08s)" [2071, 2037]
  line "E1: LTC (60.0+0.60s)" [2348, 2384]
  line "E1: VLTC (2m24s+1.12s)" [2410, 2495]
  line "P1: STC (8.0+0.08s)" [2107, 2194]
  line "P1: LTC (60.0+0.60s)" [2331, 2406]
  line "P1: VLTC (2m24s+1.12s)" [2471, 2498]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 11.13 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2498 | 51 | 128 | 51% | 2480 | 30% |
|  |  | E1 | 2495 | 38 | 248 | 52% | 2469 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2406 | 58 | 102 | 54% | 2357 | 28% |
|  |  | E1 | 2384 | 40 | 220 | 51% | 2369 | 21% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2194 | 50 | 140 | 52% | 2172 | 19% |
|  |  | E1 | 2037 | 44 | 182 | 51% | 2030 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 11.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2410 | 36 | 280 | 48% | 2431 | 16% |
|  |  | P1 | 2471 | 50 | 142 | 55% | 2419 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2348 | 34 | 320 | 46% | 2392 | 15% |
|  |  | P1 | 2331 | 54 | 126 | 49% | 2338 | 13% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2107 | 52 | 136 | 48% | 2126 | 15% |
|  |  | E1 | 2071 | 31 | 398 | 55% | 2018 | 15% |