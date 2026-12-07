# Engine: Crustik

Author: Dejon Eltahan

Home: https://github.com/Dejon51/Crustik

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.5.0 | 2026-11-16 | 3001<sub>(+425) | 3274<sub>(+392) | 3333<sub>(+376) |  |
| 0.3.0 | 2026-08-27 | 2576 | 2882 | 2957 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.5.0 | 2026-11-16 | 3081<sub>(+465) | 3303<sub>(+384) | 3355<sub>(+376) |  |
| 0.3.0 | 2026-08-27 | 2616 | 2919 | 2979 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.3.0 | 2026-08-27 | 2655 | 2928 | 3004 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Crustik+<version>&body=###%20Engine%20name%0ACrustik%0A%0A###%20Version%0A0.3.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 06:06:01

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.3.0", "0.5.0"]
  y-axis "Elo Rating" 2500 --> 3400
  line "E1: STC (8.0+0.08s)" [2576, 3001]
  line "E1: LTC (60.0+0.60s)" [2882, 3274]
  line "E1: VLTC (2m24s+1.12s)" [2957, 3333]
  line "P1: STC (8.0+0.08s)" [2616, 3081]
  line "P1: LTC (60.0+0.60s)" [2919, 3303]
  line "P1: VLTC (2m24s+1.12s)" [2979, 3355]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3355 | 34 | 224 | 51% | 3341 | 66% |
|  |  | E1 | 3333 | 29 | 312 | 52% | 3314 | 68% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3303 | 34 | 230 | 51% | 3294 | 63% |
|  |  | E1 | 3274 | 28 | 336 | 51% | 3267 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3081 | 36 | 212 | 51% | 3069 | 55% |
|  |  | E1 | 3001 | 30 | 312 | 51% | 2993 | 49% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2957 | 26 | 444 | 49% | 2963 | 45% |
|  |  | T1 | 3004 | 33 | 282 | 51% | 3000 | 43% |
|  |  | P1 | 2979 | 35 | 246 | 51% | 2969 | 46% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2882 | 27 | 430 | 49% | 2890 | 41% |
|  |  | T1 | 2928 | 33 | 270 | 51% | 2916 | 46% |
|  |  | P1 | 2919 | 34 | 258 | 50% | 2919 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2655 | 34 | 272 | 50% | 2651 | 38% |
|  |  | P1 | 2616 | 30 | 338 | 51% | 2612 | 39% |
|  |  | E1 | 2576 | 29 | 382 | 48% | 2592 | 34% |