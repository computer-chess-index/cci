# Engine: Roxie

Author: 

Home: https://github.com/sham-404/roxie

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-30 | 2687<sub>(+735) | 3025<sub>(+685) | 3133<sub>(+684) |  |
| 0.6.3 | 2026-07-22 | 1952 | 2340 | 2449 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-30 | 2678<sub>(+687) | 3004<sub>(+698) | 3133<sub>(+679) |  |
| 0.6.3 | 2026-07-22 | 1991 | 2306 | 2454 |  |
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

Generated: 2026-12-03 05:43:38

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.6.3", "0.7.0"]
  y-axis "Elo Rating" 1900 --> 3200
  line "E1: STC (8.0+0.08s)" [1952, 2687]
  line "E1: LTC (60.0+0.60s)" [2340, 3025]
  line "E1: VLTC (2m24s+1.12s)" [2449, 3133]
  line "P1: STC (8.0+0.08s)" [1991, 2678]
  line "P1: LTC (60.0+0.60s)" [2306, 3004]
  line "P1: VLTC (2m24s+1.12s)" [2454, 3133]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3133 | 46 | 144 | 56% | 3071 | 46% |
|  |  | E1 | 3133 | 39 | 228 | 57% | 3047 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3004 | 51 | 116 | 56% | 2948 | 44% |
|  |  | E1 | 3025 | 32 | 320 | 55% | 2961 | 35% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2678 | 111 | 36 | 71% | 2403 | 19% |
|  |  | E1 | 2687 | 37 | 268 | 58% | 2585 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.3 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2518 | 31 | 352 | 50% | 2516 | 32% |
|  |  | P1 | 2454 | 37 | 248 | 50% | 2437 | 33% |
|  |  | E1 | 2449 | 29 | 416 | 46% | 2484 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2367 | 31 | 352 | 46% | 2407 | 26% |
|  |  | P1 | 2306 | 38 | 240 | 49% | 2340 | 29% |
|  |  | E1 | 2340 | 29 | 404 | 49% | 2367 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2041 | 31 | 376 | 46% | 2088 | 24% |
|  |  | P1 | 1991 | 36 | 276 | 52% | 1955 | 25% |
|  |  | E1 | 1952 | 29 | 418 | 49% | 1955 | 22% |