# Engine: Booot

Author: Alex Morozov

Home: https://github.com/booot76/Booot-chess-engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.4 | 2025-02-25 | 3150<sub>(+65) | 3402<sub>(+84) | 3515<sub>(+121) |  |
| 7.3 | 2024-01-28 | 3085 | 3318 | 3394 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.4 | 2025-02-25 | 3216<sub>(+41) | 3460<sub>(+85) | 3511<sub>(+166) |  |
| 7.3 | 2024-01-28 | 3175 | 3375 | 3345 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 7.4 | 2025-02-25 | 3241 | 3456 | 3499 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Booot+<version>&body=###%20Engine%20name%0ABooot%0A%0A###%20Version%0A7.4" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 05:50:26

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["7.3", "7.4"]
  y-axis "Elo Rating" 3000 --> 3600
  line "E1: STC (8.0+0.08s)" [3085, 3150]
  line "E1: LTC (60.0+0.60s)" [3318, 3402]
  line "E1: VLTC (2m24s+1.12s)" [3394, 3515]
  line "P1: STC (8.0+0.08s)" [3175, 3216]
  line "P1: LTC (60.0+0.60s)" [3375, 3460]
  line "P1: VLTC (2m24s+1.12s)" [3345, 3511]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.4 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3515 | 31 | 270 | 52% | 3472 | 74% |
|  |  | T1 | 3499 | 23 | 460 | 51% | 3486 | 80% |
|  |  | P1 | 3511 | 38 | 176 | 54% | 3441 | 78% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3402 | 25 | 392 | 54% | 3339 | 75% |
|  |  | T1 | 3456 | 21 | 572 | 50% | 3445 | 76% |
|  |  | P1 | 3460 | 36 | 184 | 51% | 3418 | 78% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3150 | 24 | 456 | 48% | 3162 | 63% |
|  |  | T1 | 3241 | 19 | 750 | 50% | 3237 | 58% |
|  |  | P1 | 3216 | 29 | 306 | 49% | 3224 | 63% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3345 | 96 | 32 | 67% | 3183 | 53% |
|  |  | E1 | 3394 | 67 | 66 | 58% | 3267 | 53% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3375 | 100 | 28 | 59% | 3255 | 61% |
|  |  | E1 | 3318 | 51 | 104 | 53% | 3285 | 61% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3175 | 91 | 40 | 55% | 3101 | 35% |
|  |  | E1 | 3085 | 50 | 114 | 48% | 3101 | 52% |