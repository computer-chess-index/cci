# Engine: Fructosita

Author: Antonio Espinosa

Home: https://github.com/josantesbo/Fructosita-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.4.0 | 2026-11-25 | 2584<sub>(-20) | 2924<sub>(+48) | 2984<sub>(+7) |  |
| 3.3.0 | 2026-11-03 | 2604 | 2876 | 2977 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.4.0 | 2026-11-25 | 2608<sub>(+96) | 2827<sub>(-53) | 2947<sub>(+11) |  |
| 3.3.0 | 2026-11-03 | 2512 | 2880 | 2936 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.3.0 | 2026-11-03 | 2512 | 2880 | 2936 |  |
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

Generated: 2026-11-30 05:38:39

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.3.0", "3.4.0"]
  y-axis "Elo Rating" 2500 --> 3000
  line "E1: STC (8.0+0.08s)" [2604, 2584]
  line "E1: LTC (60.0+0.60s)" [2876, 2924]
  line "E1: VLTC (2m24s+1.12s)" [2977, 2984]
  line "P1: STC (8.0+0.08s)" [2512, 2608]
  line "P1: LTC (60.0+0.60s)" [2880, 2827]
  line "P1: VLTC (2m24s+1.12s)" [2936, 2947]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2947 | 42 | 172 | 51% | 2939 | 42% |
|  |  | E1 | 2984 | 35 | 252 | 47% | 3006 | 42% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2827 | 96 | 36 | 46% | 2870 | 25% |
|  |  | E1 | 2924 | 33 | 276 | 52% | 2905 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2608 | 42 | 186 | 56% | 2553 | 30% |
|  |  | E1 | 2584 | 44 | 164 | 49% | 2592 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2936 | 40 | 202 | 50% | 2938 | 35% |
|  |  | E1 | 2977 | 30 | 368 | 51% | 2969 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2880 | 38 | 222 | 55% | 2780 | 42% |
|  |  | E1 | 2876 | 29 | 414 | 55% | 2766 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2512 | 37 | 272 | 59% | 2306 | 30% |
|  |  | E1 | 2604 | 32 | 392 | 61% | 2306 | 26% |