# Engine: Sapling

Author: Timothy Jones

Home: https://github.com/Timmoth/Sapling

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.1.0 | 2026-10-31 | 3062<sub>(+20) | 3310<sub>(-6) | 3402<sub>(+11) |  |
| 2.0.0 | 2026-10-21 | 3042 | 3316 | 3391 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.1.0 | 2026-10-31 | 3087<sub>(+62) | 3290<sub>(-24) | 3372<sub>(+17) |  |
| 2.0.0 | 2026-10-21 | 3025 | 3314 | 3355 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0.0 | 2026-10-21 | 3025 | 3314 | 3355 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Sapling+<version>&body=###%20Engine%20name%0ASapling%0A%0A###%20Version%0A2.1.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-01 05:43:16

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.0.0", "2.1.0"]
  y-axis "Elo Rating" 3000 --> 3500
  line "E1: STC (8.0+0.08s)" [3042, 3062]
  line "E1: LTC (60.0+0.60s)" [3316, 3310]
  line "E1: VLTC (2m24s+1.12s)" [3391, 3402]
  line "P1: STC (8.0+0.08s)" [3025, 3087]
  line "P1: LTC (60.0+0.60s)" [3314, 3290]
  line "P1: VLTC (2m24s+1.12s)" [3355, 3372]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3402 | 27 | 332 | 50% | 3405 | 74% |
|  |  | P1 | 3372 | 38 | 168 | 49% | 3379 | 74% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3310 | 26 | 394 | 48% | 3322 | 66% |
|  |  | P1 | 3290 | 29 | 304 | 52% | 3278 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3062 | 29 | 336 | 51% | 3055 | 47% |
|  |  | P1 | 3087 | 35 | 218 | 52% | 3074 | 60% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3355 | 38 | 258 | 67% | 2730 | 48% |
|  |  | E1 | 3391 | 29 | 368 | 61% | 3027 | 53% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3314 | 39 | 242 | 68% | 2682 | 48% |
|  |  | E1 | 3316 | 26 | 456 | 60% | 3032 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3025 | 40 | 240 | 66% | 2489 | 40% |
|  |  | E1 | 3042 | 31 | 348 | 56% | 2797 | 43% |