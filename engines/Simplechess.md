# Engine: Simplechess

Author: Sam Moore

Home: https://github.com/LinkLikesLattes/SimpleChess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.7.0 | 2026-11-06 | 3159<sub>(+81) | 3424<sub>(+84) | 3459<sub>(+35) |  |
| 3.6.0 | 2026-10-19 | 3078 | 3340 | 3424 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.7.0 | 2026-11-06 | 3240<sub>(+67) | 3424<sub>(+25) | 3467<sub>(+14) |  |
| 3.6.0 | 2026-10-19 | 3173 | 3399 | 3453 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.6.0 | 2026-10-19 | 3173 | 3399 | 3453 |  |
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

Generated: 2026-12-06 09:55:54

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.6.0", "3.7.0"]
  y-axis "Elo Rating" 3000 --> 3500
  line "E1: STC (8.0+0.08s)" [3078, 3159]
  line "E1: LTC (60.0+0.60s)" [3340, 3424]
  line "E1: VLTC (2m24s+1.12s)" [3424, 3459]
  line "P1: STC (8.0+0.08s)" [3173, 3240]
  line "P1: LTC (60.0+0.60s)" [3399, 3424]
  line "P1: VLTC (2m24s+1.12s)" [3453, 3467]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3467 | 43 | 132 | 50% | 3471 | 72% |
|  |  | E1 | 3459 | 32 | 236 | 50% | 3459 | 73% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3424 | 33 | 228 | 48% | 3440 | 73% |
|  |  | E1 | 3424 | 27 | 352 | 50% | 3421 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3240 | 32 | 250 | 49% | 3252 | 64% |
|  |  | E1 | 3159 | 25 | 440 | 51% | 3148 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3424 | 30 | 310 | 54% | 3353 | 63% |
|  |  | P1 | 3453 | 36 | 200 | 58% | 3353 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3340 | 27 | 402 | 52% | 3281 | 54% |
|  |  | P1 | 3399 | 36 | 216 | 56% | 3275 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3173 | 34 | 276 | 56% | 2994 | 45% |
|  |  | E1 | 3078 | 30 | 368 | 56% | 2905 | 43% |