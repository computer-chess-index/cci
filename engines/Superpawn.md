# Engine: Superpawn

Author: John Byrd

Home: https://github.com/johnwbyrd/superpawn

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.2 | 2026-11-08 | 3197<sub>(+196) | 3422<sub>(+116) | 3470<sub>(+92) |  |
| 1.9.1 | 2026-10-18 | 3001<sub>(+208) | 3306<sub>(+189) | 3378<sub>(+195) |  |
| 1.9.0 | 2026-10-16 | 2793 | 3117 | 3183 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.2 | 2026-11-08 | 3190<sub>(+148) | 3378<sub>(+80) | 3456<sub>(+116) |  |
| 1.9.1 | 2026-10-18 | 3042<sub>(+179) | 3298<sub>(+155) | 3340<sub>(+131) |  |
| 1.9.0 | 2026-10-16 | 2863 | 3143 | 3209 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.0 | 2026-10-16 | 2863 | 3143 | 3209 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Superpawn+<version>&body=###%20Engine%20name%0ASuperpawn%0A%0A###%20Version%0A1.9.2" target="_blank">Submit new version</a>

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

Generated: 2026-12-04 05:44:15

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.9.0", "1.9.1", "1.9.2"]
  y-axis "Elo Rating" 2700 --> 3500
  line "E1: STC (8.0+0.08s)" [2793, 3001, 3197]
  line "E1: LTC (60.0+0.60s)" [3117, 3306, 3422]
  line "E1: VLTC (2m24s+1.12s)" [3183, 3378, 3470]
  line "P1: STC (8.0+0.08s)" [2863, 3042, 3190]
  line "P1: LTC (60.0+0.60s)" [3143, 3298, 3378]
  line "P1: VLTC (2m24s+1.12s)" [3209, 3340, 3456]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3456 | 30 | 278 | 53% | 3434 | 76% |
|  |  | E1 | 3470 | 30 | 282 | 51% | 3463 | 74% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3378 | 39 | 160 | 51% | 3370 | 75% |
|  |  | E1 | 3422 | 25 | 422 | 53% | 3402 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3190 | 30 | 290 | 51% | 3182 | 62% |
|  |  | E1 | 3197 | 28 | 358 | 53% | 3177 | 56% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3340 | 35 | 214 | 52% | 3329 | 63% |
|  |  | E1 | 3378 | 27 | 362 | 52% | 3367 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3298 | 32 | 260 | 49% | 3305 | 59% |
|  |  | E1 | 3306 | 29 | 318 | 53% | 3287 | 57% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3001 | 27 | 420 | 53% | 2977 | 39% |
|  |  | P1 | 3042 | 39 | 192 | 49% | 3044 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3209 | 42 | 194 | 60% | 2975 | 39% |
|  |  | E1 | 3183 | 34 | 292 | 55% | 3029 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3143 | 50 | 150 | 62% | 2830 | 32% |
|  |  | E1 | 3117 | 42 | 214 | 62% | 2828 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2863 | 47 | 176 | 58% | 2645 | 26% |
|  |  | E1 | 2793 | 42 | 220 | 61% | 2542 | 26% |