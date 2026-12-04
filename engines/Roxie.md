# Engine: Roxie

Author: 

Home: https://github.com/sham-404/roxie

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-30 | 2688<sub>(+733) | 3006<sub>(+666) | 3112<sub>(+663) |  |
| 0.6.3 | 2026-07-22 | 1955 | 2340 | 2449 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-30 | 2680<sub>(+690) | 3016<sub>(+703) | 3137<sub>(+681) |  |
| 0.6.3 | 2026-07-22 | 1990 | 2313 | 2456 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.3 | 2026-07-22 | 2041 | 2367 | 2518 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Roxie+<version>&body=###%20Engine%20name%0ARoxie%0A%0A###%20Version%0A0.6.3" target="_blank">Submit new version</a>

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

Generated: 2026-12-04 05:43:04

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.6.3", "0.7.0"]
  y-axis "Elo Rating" 1900 --> 3200
  line "E1: STC (8.0+0.08s)" [1955, 2688]
  line "E1: LTC (60.0+0.60s)" [2340, 3006]
  line "E1: VLTC (2m24s+1.12s)" [2449, 3112]
  line "P1: STC (8.0+0.08s)" [1990, 2680]
  line "P1: LTC (60.0+0.60s)" [2313, 3016]
  line "P1: VLTC (2m24s+1.12s)" [2456, 3137]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3137 | 42 | 168 | 55% | 3081 | 47% |
|  |  | E1 | 3112 | 35 | 272 | 54% | 3058 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3016 | 47 | 136 | 56% | 2958 | 49% |
|  |  | E1 | 3006 | 29 | 384 | 52% | 2969 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2680 | 99 | 44 | 67% | 2453 | 16% |
|  |  | E1 | 2688 | 36 | 280 | 58% | 2591 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.3 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2518 | 31 | 352 | 50% | 2516 | 32% |
|  |  | P1 | 2456 | 37 | 248 | 50% | 2438 | 33% |
|  |  | E1 | 2449 | 29 | 416 | 46% | 2484 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2367 | 31 | 352 | 46% | 2407 | 26% |
|  |  | P1 | 2313 | 38 | 244 | 49% | 2340 | 29% |
|  |  | E1 | 2340 | 29 | 404 | 49% | 2367 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2041 | 31 | 376 | 46% | 2088 | 24% |
|  |  | P1 | 1990 | 36 | 280 | 52% | 1956 | 25% |
|  |  | E1 | 1955 | 29 | 422 | 50% | 1955 | 22% |