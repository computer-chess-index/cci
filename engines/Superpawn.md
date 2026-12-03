# Engine: Superpawn

Author: John Byrd

Home: https://github.com/johnwbyrd/superpawn

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.2 | 2026-11-08 | 3198<sub>(+198) | 3421<sub>(+115) | 3471<sub>(+93) |  |
| 1.9.1 | 2026-10-18 | 3000<sub>(+208) | 3306<sub>(+189) | 3378<sub>(+195) |  |
| 1.9.0 | 2026-10-16 | 2792 | 3117 | 3183 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.2 | 2026-11-08 | 3190<sub>(+148) | 3375<sub>(+77) | 3456<sub>(+116) |  |
| 1.9.1 | 2026-10-18 | 3042<sub>(+179) | 3298<sub>(+155) | 3340<sub>(+132) |  |
| 1.9.0 | 2026-10-16 | 2863 | 3143 | 3208 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.0 | 2026-10-16 | 2863 | 3143 | 3208 |  |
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

Generated: 2026-12-03 05:44:53

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.9.0", "1.9.1", "1.9.2"]
  y-axis "Elo Rating" 2700 --> 3500
  line "E1: STC (8.0+0.08s)" [2792, 3000, 3198]
  line "E1: LTC (60.0+0.60s)" [3117, 3306, 3421]
  line "E1: VLTC (2m24s+1.12s)" [3183, 3378, 3471]
  line "P1: STC (8.0+0.08s)" [2863, 3042, 3190]
  line "P1: LTC (60.0+0.60s)" [3143, 3298, 3375]
  line "P1: VLTC (2m24s+1.12s)" [3208, 3340, 3456]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3456 | 30 | 278 | 53% | 3433 | 76% |
|  |  | E1 | 3471 | 30 | 274 | 51% | 3463 | 73% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3375 | 40 | 148 | 51% | 3367 | 76% |
|  |  | E1 | 3421 | 25 | 402 | 53% | 3401 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3190 | 30 | 286 | 51% | 3182 | 61% |
|  |  | E1 | 3198 | 28 | 354 | 53% | 3177 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3340 | 35 | 214 | 52% | 3329 | 63% |
|  |  | E1 | 3378 | 27 | 362 | 52% | 3367 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3306 | 29 | 318 | 53% | 3287 | 57% |
|  |  | P1 | 3298 | 32 | 260 | 49% | 3305 | 59% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3000 | 27 | 416 | 53% | 2977 | 39% |
|  |  | P1 | 3042 | 40 | 184 | 49% | 3044 | 46% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3208 | 42 | 194 | 60% | 2975 | 39% |
|  |  | E1 | 3183 | 34 | 292 | 55% | 3029 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3143 | 50 | 150 | 62% | 2828 | 32% |
|  |  | E1 | 3117 | 42 | 214 | 62% | 2828 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2863 | 47 | 176 | 58% | 2643 | 26% |
|  |  | E1 | 2792 | 42 | 220 | 61% | 2542 | 26% |