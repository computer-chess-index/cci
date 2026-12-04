# Engine: Fructosita

Author: Antonio Espinosa

Home: https://github.com/josantesbo/Fructosita-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.4.0 | 2026-11-25 | 2622<sub>(+21) | 2916<sub>(+43) | 2981<sub>(+7) |  |
| 3.3.0 | 2026-11-03 | 2601 | 2873 | 2974 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.4.0 | 2026-11-25 | 2615<sub>(+100) | 2823<sub>(-57) | 2971<sub>(+31) |  |
| 3.3.0 | 2026-11-03 | 2515 | 2880 | 2940 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.3.0 | 2026-11-03 | 2515 | 2880 | 2940 |  |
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

Generated: 2026-12-04 05:38:49

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.3.0", "3.4.0"]
  y-axis "Elo Rating" 2500 --> 3000
  line "E1: STC (8.0+0.08s)" [2601, 2622]
  line "E1: LTC (60.0+0.60s)" [2873, 2916]
  line "E1: VLTC (2m24s+1.12s)" [2974, 2981]
  line "P1: STC (8.0+0.08s)" [2515, 2615]
  line "P1: LTC (60.0+0.60s)" [2880, 2823]
  line "P1: VLTC (2m24s+1.12s)" [2940, 2971]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2971 | 34 | 258 | 53% | 2944 | 42% |
|  |  | E1 | 2981 | 33 | 272 | 47% | 3002 | 44% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2823 | 58 | 92 | 48% | 2844 | 35% |
|  |  | E1 | 2916 | 32 | 304 | 51% | 2904 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2615 | 38 | 226 | 56% | 2565 | 30% |
|  |  | E1 | 2622 | 33 | 292 | 52% | 2604 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2940 | 39 | 210 | 51% | 2936 | 35% |
|  |  | E1 | 2974 | 29 | 372 | 51% | 2966 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2880 | 38 | 222 | 55% | 2778 | 42% |
|  |  | E1 | 2873 | 29 | 422 | 55% | 2765 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2515 | 37 | 276 | 59% | 2310 | 30% |
|  |  | E1 | 2601 | 32 | 392 | 61% | 2303 | 26% |