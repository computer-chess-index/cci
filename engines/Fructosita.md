# Engine: Fructosita

Author: Antonio Espinosa

Home: https://github.com/josantesbo/Fructosita-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.4.0 | 2026-11-25 | 2574<sub>(+18) | 2869<sub>(+41) | 2935<sub>(+5) |  |
| 3.3.0 | 2026-11-03 | 2556 | 2828 | 2930 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.4.0 | 2026-11-25 | 2619<sub>(+99) | 2835<sub>(-42) | 2978<sub>(+31) |  |
| 3.3.0 | 2026-11-03 | 2520 | 2877 | 2947 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.3.0 | 2026-11-03 | 2520 | 2877 | 2947 |  |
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

Generated: 2026-12-07 06:21:26

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.3.0", "3.4.0"]
  y-axis "Elo Rating" 2500 --> 3000
  line "E1: STC (8.0+0.08s)" [2556, 2574]
  line "E1: LTC (60.0+0.60s)" [2828, 2869]
  line "E1: VLTC (2m24s+1.12s)" [2930, 2935]
  line "P1: STC (8.0+0.08s)" [2520, 2619]
  line "P1: LTC (60.0+0.60s)" [2877, 2835]
  line "P1: VLTC (2m24s+1.12s)" [2947, 2978]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2978 | 34 | 260 | 53% | 2951 | 42% |
|  |  | E1 | 2935 | 32 | 292 | 47% | 2957 | 45% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2835 | 51 | 120 | 49% | 2844 | 33% |
|  |  | E1 | 2869 | 31 | 312 | 51% | 2859 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2619 | 37 | 242 | 55% | 2573 | 29% |
|  |  | E1 | 2574 | 33 | 292 | 52% | 2558 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2947 | 38 | 218 | 51% | 2943 | 36% |
|  |  | E1 | 2930 | 29 | 376 | 51% | 2923 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2877 | 37 | 238 | 54% | 2790 | 41% |
|  |  | E1 | 2828 | 29 | 422 | 55% | 2720 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2520 | 37 | 276 | 59% | 2314 | 30% |
|  |  | E1 | 2556 | 32 | 392 | 61% | 2261 | 26% |