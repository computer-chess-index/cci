# Engine: Fructosita

Author: Antonio Espinosa

Home: https://github.com/josantesbo/Fructosita-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.4.0 | 2026-11-25 | 2573<sub>(+19) | 2865<sub>(+38) | 2932<sub>(+5) |  |
| 3.3.0 | 2026-11-03 | 2554 | 2827 | 2927 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.4.0 | 2026-11-25 | 2612<sub>(+100) | 2815<sub>(-54) | 2969<sub>(+31) |  |
| 3.3.0 | 2026-11-03 | 2512 | 2869 | 2938 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.3.0 | 2026-11-03 | 2512 | 2869 | 2938 |  |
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

Generated: 2026-12-06 08:53:41

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.3.0", "3.4.0"]
  y-axis "Elo Rating" 2500 --> 3000
  line "E1: STC (8.0+0.08s)" [2554, 2573]
  line "E1: LTC (60.0+0.60s)" [2827, 2865]
  line "E1: VLTC (2m24s+1.12s)" [2927, 2932]
  line "P1: STC (8.0+0.08s)" [2512, 2612]
  line "P1: LTC (60.0+0.60s)" [2869, 2815]
  line "P1: VLTC (2m24s+1.12s)" [2938, 2969]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2969 | 34 | 260 | 53% | 2943 | 42% |
|  |  | E1 | 2932 | 33 | 280 | 47% | 2957 | 45% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2815 | 53 | 112 | 48% | 2836 | 35% |
|  |  | E1 | 2865 | 32 | 308 | 51% | 2857 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2612 | 37 | 242 | 55% | 2565 | 29% |
|  |  | E1 | 2573 | 33 | 292 | 52% | 2557 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2927 | 29 | 372 | 51% | 2920 | 34% |
|  |  | P1 | 2938 | 38 | 218 | 51% | 2935 | 36% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2827 | 29 | 422 | 55% | 2719 | 34% |
|  |  | P1 | 2869 | 37 | 234 | 54% | 2781 | 42% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2554 | 32 | 392 | 61% | 2260 | 26% |
|  |  | P1 | 2512 | 37 | 276 | 59% | 2307 | 30% |