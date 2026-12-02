# Engine: Liora

Author: Louis Simonet

Home: https://github.com/LFM57/liora-chess-engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.13 | 2026-11-19 | 2083<sub>(-30) | 2430<sub>(+45) | 2541<sub>(+89) |  |
| 11.0 | 2026-10-29 | 2113 | 2385 | 2452 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.13 | 2026-11-19 | 2194<sub>(+80) | 2398<sub>(+67) | 2489<sub>(+25) |  |
| 11.0 | 2026-10-29 | 2114 | 2331 | 2464 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.0 | 2026-10-29 | 2114 | 2331 | 2464 |  |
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

Generated: 2026-12-02 05:40:09

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["11.0", "11.13"]
  y-axis "Elo Rating" 2000 --> 2600
  line "E1: STC (8.0+0.08s)" [2113, 2083]
  line "E1: LTC (60.0+0.60s)" [2385, 2430]
  line "E1: VLTC (2m24s+1.12s)" [2452, 2541]
  line "P1: STC (8.0+0.08s)" [2114, 2194]
  line "P1: LTC (60.0+0.60s)" [2331, 2398]
  line "P1: VLTC (2m24s+1.12s)" [2464, 2489]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 11.13 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2489 | 51 | 128 | 51% | 2473 | 30% |
|  |  | E1 | 2541 | 40 | 232 | 52% | 2514 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2398 | 59 | 98 | 55% | 2348 | 30% |
|  |  | E1 | 2430 | 40 | 220 | 51% | 2415 | 21% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2194 | 51 | 136 | 53% | 2165 | 19% |
|  |  | E1 | 2083 | 44 | 182 | 51% | 2076 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 11.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2464 | 50 | 142 | 55% | 2412 | 20% |
|  |  | E1 | 2452 | 37 | 268 | 47% | 2480 | 16% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2331 | 58 | 110 | 50% | 2333 | 14% |
|  |  | E1 | 2385 | 35 | 308 | 45% | 2441 | 14% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2114 | 53 | 132 | 49% | 2121 | 15% |
|  |  | E1 | 2113 | 32 | 370 | 55% | 2059 | 15% |