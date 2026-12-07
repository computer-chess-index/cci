# Engine: Buster

Author: Anders Carlsson

Home: https://github.com/andersrcarlsson-stack/Buster-Chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.4 | 2026-11-05 | 2155<sub>(+17) | 2452<sub>(-44) | 2576<sub>(+7) |  |
| 7.0.3 | 2026-10-29 | 2138<sub>(-41) | 2496<sub>(-45) | 2569<sub>(+16) |  |
| 7.0.2 | 2026-09-26 | 2179 | 2541 | 2553 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.4 | 2026-11-05 | 2232<sub>(+30) | 2525<sub>(+21) | 2579<sub>(+44) |  |
| 7.0.3 | 2026-10-29 | 2202<sub>(-19) | 2504<sub>(-65) | 2535<sub>(-92) |  |
| 7.0.2 | 2026-09-26 | 2221 | 2569 | 2627 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.0.2 | 2026-09-26 | 2221 | 2569 | 2627 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Buster+<version>&body=###%20Engine%20name%0ABuster%0A%0A###%20Version%0A7.0.4" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 05:51:58

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["7.0.2", "7.0.3", "7.0.4"]
  y-axis "Elo Rating" 2100 --> 2700
  line "E1: STC (8.0+0.08s)" [2179, 2138, 2155]
  line "E1: LTC (60.0+0.60s)" [2541, 2496, 2452]
  line "E1: VLTC (2m24s+1.12s)" [2553, 2569, 2576]
  line "P1: STC (8.0+0.08s)" [2221, 2202, 2232]
  line "P1: LTC (60.0+0.60s)" [2569, 2504, 2525]
  line "P1: VLTC (2m24s+1.12s)" [2627, 2535, 2579]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2579 | 43 | 184 | 49% | 2589 | 29% |
|  |  | E1 | 2576 | 31 | 356 | 48% | 2587 | 27% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2525 | 37 | 244 | 49% | 2527 | 32% |
|  |  | E1 | 2452 | 34 | 300 | 52% | 2431 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2232 | 40 | 212 | 49% | 2245 | 28% |
|  |  | E1 | 2155 | 34 | 296 | 52% | 2136 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2535 | 45 | 168 | 56% | 2464 | 32% |
|  |  | E1 | 2569 | 37 | 260 | 53% | 2533 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2504 | 44 | 188 | 57% | 2380 | 28% |
|  |  | E1 | 2496 | 30 | 396 | 57% | 2398 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2202 | 43 | 206 | 57% | 2107 | 26% |
|  |  | E1 | 2138 | 39 | 244 | 55% | 2066 | 19% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2553 | 36 | 260 | 54% | 2515 | 30% |
|  |  | P1 | 2627 | 43 | 178 | 49% | 2631 | 33% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2541 | 37 | 248 | 52% | 2526 | 27% |
|  |  | P1 | 2569 | 41 | 192 | 50% | 2569 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2179 | 35 | 280 | 49% | 2190 | 28% |
|  |  | P1 | 2221 | 52 | 128 | 54% | 2190 | 24% |