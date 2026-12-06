# Engine: Roxie

Author: Sham Sujith

Home: https://github.com/sham-404/roxie

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-30 | 2639<sub>(+733) | 2959<sub>(+668) | 3063<sub>(+661) |  |
| 0.6.3 | 2026-07-22 | 1906 | 2291 | 2402 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-30 | 2759<sub>(+773) | 3015<sub>(+705) | 3135<sub>(+682) |  |
| 0.6.3 | 2026-07-22 | 1986 | 2310 | 2453 |  |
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

Generated: 2026-12-06 09:48:57

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.6.3", "0.7.0"]
  y-axis "Elo Rating" 1900 --> 3200
  line "E1: STC (8.0+0.08s)" [1906, 2639]
  line "E1: LTC (60.0+0.60s)" [2291, 2959]
  line "E1: VLTC (2m24s+1.12s)" [2402, 3063]
  line "P1: STC (8.0+0.08s)" [1986, 2759]
  line "P1: LTC (60.0+0.60s)" [2310, 3015]
  line "P1: VLTC (2m24s+1.12s)" [2453, 3135]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3135 | 42 | 172 | 55% | 3081 | 47% |
|  |  | E1 | 3063 | 31 | 332 | 53% | 3017 | 36% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3015 | 44 | 150 | 55% | 2961 | 49% |
|  |  | E1 | 2959 | 29 | 384 | 52% | 2921 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2759 | 46 | 164 | 58% | 2664 | 29% |
|  |  | E1 | 2639 | 36 | 288 | 57% | 2547 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.3 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2518 | 31 | 352 | 50% | 2516 | 32% |
|  |  | P1 | 2453 | 37 | 248 | 50% | 2435 | 33% |
|  |  | E1 | 2402 | 29 | 416 | 46% | 2438 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2310 | 38 | 244 | 49% | 2336 | 29% |
|  |  | E1 | 2291 | 29 | 408 | 49% | 2318 | 25% |
|  |  | T1 | 2367 | 31 | 352 | 46% | 2407 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1986 | 36 | 280 | 52% | 1952 | 25% |
|  |  | E1 | 1906 | 29 | 422 | 50% | 1908 | 22% |
|  |  | T1 | 2041 | 31 | 376 | 46% | 2088 | 24% |