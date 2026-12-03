# Engine: Fructosita

Author: Antonio Espinosa

Home: https://github.com/josantesbo/Fructosita-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.4.0 | 2026-11-25 | 2626<sub>(+25) | 2915<sub>(+45) | 2979<sub>(+6) |  |
| 3.3.0 | 2026-11-03 | 2601 | 2870 | 2973 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.4.0 | 2026-11-25 | 2619<sub>(+107) | 2822<sub>(-56) | 2944<sub>(+6) |  |
| 3.3.0 | 2026-11-03 | 2512 | 2878 | 2938 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.3.0 | 2026-11-03 | 2512 | 2878 | 2938 |  |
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

Generated: 2026-12-03 05:39:13

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.3.0", "3.4.0"]
  y-axis "Elo Rating" 2500 --> 3000
  line "E1: STC (8.0+0.08s)" [2601, 2626]
  line "E1: LTC (60.0+0.60s)" [2870, 2915]
  line "E1: VLTC (2m24s+1.12s)" [2973, 2979]
  line "P1: STC (8.0+0.08s)" [2512, 2619]
  line "P1: LTC (60.0+0.60s)" [2878, 2822]
  line "P1: VLTC (2m24s+1.12s)" [2938, 2944]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2944 | 39 | 196 | 51% | 2938 | 42% |
|  |  | E1 | 2979 | 33 | 268 | 47% | 3002 | 44% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2822 | 61 | 84 | 48% | 2846 | 36% |
|  |  | E1 | 2915 | 32 | 292 | 51% | 2904 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2619 | 39 | 222 | 56% | 2562 | 30% |
|  |  | E1 | 2626 | 34 | 276 | 53% | 2601 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2938 | 39 | 206 | 51% | 2936 | 35% |
|  |  | E1 | 2973 | 29 | 372 | 51% | 2965 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2878 | 38 | 222 | 55% | 2778 | 42% |
|  |  | E1 | 2870 | 29 | 418 | 55% | 2763 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2512 | 37 | 272 | 59% | 2306 | 30% |
|  |  | E1 | 2601 | 32 | 392 | 61% | 2303 | 26% |