# Engine: Roxie

Author: Sham Sujith

Home: https://github.com/sham-404/roxie

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-30 | 2642<sub>(+733) | 2961<sub>(+667) | 3069<sub>(+665) |  |
| 0.6.3 | 2026-07-22 | 1909 | 2294 | 2404 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-30 | 2754<sub>(+761) | 3016<sub>(+701) | 3140<sub>(+682) |  |
| 0.6.3 | 2026-07-22 | 1993 | 2315 | 2458 |  |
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

Generated: 2026-12-05 05:42:58

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.6.3", "0.7.0"]
  y-axis "Elo Rating" 1900 --> 3200
  line "E1: STC (8.0+0.08s)" [1909, 2642]
  line "E1: LTC (60.0+0.60s)" [2294, 2961]
  line "E1: VLTC (2m24s+1.12s)" [2404, 3069]
  line "P1: STC (8.0+0.08s)" [1993, 2754]
  line "P1: LTC (60.0+0.60s)" [2315, 3016]
  line "P1: VLTC (2m24s+1.12s)" [2458, 3140]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3140 | 42 | 172 | 55% | 3086 | 47% |
|  |  | E1 | 3069 | 34 | 280 | 54% | 3012 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3016 | 45 | 146 | 55% | 2965 | 49% |
|  |  | E1 | 2961 | 29 | 384 | 52% | 2923 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2754 | 47 | 156 | 57% | 2665 | 29% |
|  |  | E1 | 2642 | 36 | 284 | 57% | 2547 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.3 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2404 | 29 | 416 | 46% | 2439 | 28% |
|  |  | T1 | 2518 | 31 | 352 | 50% | 2516 | 32% |
|  |  | P1 | 2458 | 37 | 248 | 50% | 2441 | 33% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2294 | 29 | 404 | 49% | 2321 | 25% |
|  |  | T1 | 2367 | 31 | 352 | 46% | 2407 | 26% |
|  |  | P1 | 2315 | 38 | 244 | 49% | 2342 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1909 | 29 | 422 | 50% | 1909 | 22% |
|  |  | T1 | 2041 | 31 | 376 | 46% | 2088 | 24% |
|  |  | P1 | 1993 | 36 | 280 | 52% | 1959 | 25% |