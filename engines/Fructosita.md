# Engine: Fructosita

Author: Antonio Espinosa

Home: https://github.com/josantesbo/Fructosita-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.4.0 | 2026-11-25 | 2576<sub>(+19) | 2870<sub>(+42) | 2936<sub>(+8) |  |
| 3.3.0 | 2026-11-03 | 2557 | 2828 | 2928 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.4.0 | 2026-11-25 | 2618<sub>(+100) | 2819<sub>(-59) | 2974<sub>(+30) |  |
| 3.3.0 | 2026-11-03 | 2518 | 2878 | 2944 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.3.0 | 2026-11-03 | 2518 | 2878 | 2944 |  |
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

Generated: 2026-12-05 05:38:48

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.3.0", "3.4.0"]
  y-axis "Elo Rating" 2500 --> 3000
  line "E1: STC (8.0+0.08s)" [2557, 2576]
  line "E1: LTC (60.0+0.60s)" [2828, 2870]
  line "E1: VLTC (2m24s+1.12s)" [2928, 2936]
  line "P1: STC (8.0+0.08s)" [2518, 2618]
  line "P1: LTC (60.0+0.60s)" [2878, 2819]
  line "P1: VLTC (2m24s+1.12s)" [2944, 2974]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2936 | 33 | 276 | 47% | 2958 | 45% |
|  |  | P1 | 2974 | 34 | 258 | 53% | 2947 | 42% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2819 | 56 | 100 | 48% | 2844 | 35% |
|  |  | E1 | 2870 | 32 | 304 | 51% | 2858 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2618 | 37 | 242 | 55% | 2572 | 29% |
|  |  | E1 | 2576 | 33 | 292 | 52% | 2558 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2944 | 39 | 214 | 51% | 2939 | 36% |
|  |  | E1 | 2928 | 29 | 372 | 51% | 2921 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2878 | 37 | 230 | 55% | 2785 | 42% |
|  |  | E1 | 2828 | 29 | 422 | 55% | 2720 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2518 | 37 | 276 | 59% | 2313 | 30% |
|  |  | E1 | 2557 | 32 | 392 | 61% | 2261 | 26% |