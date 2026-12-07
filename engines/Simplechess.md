# Engine: Simplechess

Author: Sam Moore

Home: https://github.com/LinkLikesLattes/SimpleChess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.7.0 | 2026-11-06 | 3159<sub>(+80) | 3425<sub>(+82) | 3461<sub>(+35) |  |
| 3.6.0 | 2026-10-19 | 3079 | 3343 | 3426 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.7.0 | 2026-11-06 | 3249<sub>(+68) | 3433<sub>(+26) | 3476<sub>(+11) |  |
| 3.6.0 | 2026-10-19 | 3181 | 3407 | 3465 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.6.0 | 2026-10-19 | 3181 | 3407 | 3465 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Simplechess+<version>&body=###%20Engine%20name%0ASimplechess%0A%0A###%20Version%0A3.7.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 07:20:54

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.6.0", "3.7.0"]
  y-axis "Elo Rating" 3000 --> 3500
  line "E1: STC (8.0+0.08s)" [3079, 3159]
  line "E1: LTC (60.0+0.60s)" [3343, 3425]
  line "E1: VLTC (2m24s+1.12s)" [3426, 3461]
  line "P1: STC (8.0+0.08s)" [3181, 3249]
  line "P1: LTC (60.0+0.60s)" [3407, 3433]
  line "P1: VLTC (2m24s+1.12s)" [3465, 3476]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3461 | 32 | 240 | 50% | 3461 | 73% |
|  |  | P1 | 3476 | 43 | 132 | 50% | 3479 | 72% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3425 | 27 | 352 | 50% | 3422 | 67% |
|  |  | P1 | 3433 | 33 | 228 | 48% | 3448 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3249 | 32 | 250 | 49% | 3260 | 64% |
|  |  | E1 | 3159 | 25 | 448 | 51% | 3151 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3465 | 36 | 208 | 58% | 3367 | 69% |
|  |  | E1 | 3426 | 30 | 310 | 54% | 3356 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3407 | 36 | 216 | 56% | 3285 | 63% |
|  |  | E1 | 3343 | 27 | 402 | 52% | 3282 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3181 | 34 | 280 | 55% | 3005 | 45% |
|  |  | E1 | 3079 | 30 | 368 | 56% | 2908 | 43% |