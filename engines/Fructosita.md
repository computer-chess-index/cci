# Engine: Fructosita

Author: Antonio Espinosa

Home: https://github.com/josantesbo/Fructosita-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.4.0 | 2026-11-25 | 2585<sub>(-19) | 2928<sub>(+54) | 2986<sub>(+11) |  |
| 3.3.0 | 2026-11-03 | 2604 | 2874 | 2975 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.4.0 | 2026-11-25 | 2608<sub>(+98) | 2823<sub>(-54) | 2944<sub>(+10) |  |
| 3.3.0 | 2026-11-03 | 2510 | 2877 | 2934 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.3.0 | 2026-11-03 | 2510 | 2877 | 2934 |  |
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

Generated: 2026-11-29 05:38:37

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.3.0", "3.4.0"]
  y-axis "Elo Rating" 2500 --> 3000
  line "E1: STC (8.0+0.08s)" [2604, 2585]
  line "E1: LTC (60.0+0.60s)" [2874, 2928]
  line "E1: VLTC (2m24s+1.12s)" [2975, 2986]
  line "P1: STC (8.0+0.08s)" [2510, 2608]
  line "P1: LTC (60.0+0.60s)" [2877, 2823]
  line "P1: VLTC (2m24s+1.12s)" [2934, 2944]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2944 | 42 | 172 | 51% | 2938 | 42% |
|  |  | E1 | 2986 | 36 | 232 | 47% | 3008 | 42% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2823 | 96 | 36 | 46% | 2867 | 25% |
|  |  | E1 | 2928 | 34 | 264 | 53% | 2903 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2585 | 47 | 144 | 49% | 2592 | 33% |
|  |  | P1 | 2608 | 43 | 182 | 57% | 2549 | 30% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2934 | 40 | 202 | 50% | 2936 | 35% |
|  |  | E1 | 2975 | 30 | 368 | 51% | 2967 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2877 | 38 | 222 | 55% | 2777 | 42% |
|  |  | E1 | 2874 | 29 | 414 | 55% | 2765 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2510 | 37 | 272 | 59% | 2303 | 30% |
|  |  | E1 | 2604 | 32 | 392 | 61% | 2304 | 26% |