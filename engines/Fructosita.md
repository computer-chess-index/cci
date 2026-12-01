# Engine: Fructosita

Author: Antonio Espinosa

Home: https://github.com/josantesbo/Fructosita-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.4.0 | 2026-11-25 | 2606<sub>(0) | 2923<sub>(+47) | 2985<sub>(+8) |  |
| 3.3.0 | 2026-11-03 | 2606 | 2876 | 2977 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.4.0 | 2026-11-25 | 2616<sub>(+105) | 2824<sub>(-56) | 2943<sub>(+9) |  |
| 3.3.0 | 2026-11-03 | 2511 | 2880 | 2934 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.3.0 | 2026-11-03 | 2511 | 2880 | 2934 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Fructosita+<version>&body=###%20Engine%20name%0AFructosita%0A%0A###%20Version%0A3.4.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-01 05:38:45

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.3.0", "3.4.0"]
  y-axis "Elo Rating" 2500 --> 3000
  line "E1: STC (8.0+0.08s)" [2606, 2606]
  line "E1: LTC (60.0+0.60s)" [2876, 2923]
  line "E1: VLTC (2m24s+1.12s)" [2977, 2985]
  line "P1: STC (8.0+0.08s)" [2511, 2616]
  line "P1: LTC (60.0+0.60s)" [2880, 2824]
  line "P1: VLTC (2m24s+1.12s)" [2934, 2943]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2943 | 41 | 176 | 51% | 2938 | 42% |
|  |  | E1 | 2985 | 34 | 260 | 47% | 3006 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2824 | 96 | 36 | 46% | 2869 | 25% |
|  |  | E1 | 2923 | 33 | 280 | 52% | 2907 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2616 | 42 | 194 | 57% | 2554 | 29% |
|  |  | E1 | 2606 | 42 | 180 | 52% | 2591 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2934 | 40 | 202 | 50% | 2936 | 35% |
|  |  | E1 | 2977 | 29 | 372 | 51% | 2970 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2880 | 38 | 222 | 55% | 2780 | 42% |
|  |  | E1 | 2876 | 29 | 414 | 55% | 2766 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2511 | 37 | 272 | 59% | 2306 | 30% |
|  |  | E1 | 2606 | 32 | 392 | 61% | 2306 | 26% |