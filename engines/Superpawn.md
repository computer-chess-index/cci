# Engine: Superpawn

Author: John Byrd

Home: https://github.com/johnwbyrd/superpawn

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.2 | 2026-11-08 | 3201<sub>(+197) | 3425<sub>(+115) | 3476<sub>(+94) |  |
| 1.9.1 | 2026-10-18 | 3004<sub>(+208) | 3310<sub>(+189) | 3382<sub>(+195) |  |
| 1.9.0 | 2026-10-16 | 2796 | 3121 | 3187 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.2 | 2026-11-08 | 3194<sub>(+148) | 3372<sub>(+71) | 3457<sub>(+116) |  |
| 1.9.1 | 2026-10-18 | 3046<sub>(+183) | 3301<sub>(+157) | 3341<sub>(+132) |  |
| 1.9.0 | 2026-10-16 | 2863 | 3144 | 3209 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.0 | 2026-10-16 | 2863 | 3144 | 3209 |  |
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

Generated: 2026-12-01 05:44:06

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.9.0", "1.9.1", "1.9.2"]
  y-axis "Elo Rating" 2700 --> 3500
  line "E1: STC (8.0+0.08s)" [2796, 3004, 3201]
  line "E1: LTC (60.0+0.60s)" [3121, 3310, 3425]
  line "E1: VLTC (2m24s+1.12s)" [3187, 3382, 3476]
  line "P1: STC (8.0+0.08s)" [2863, 3046, 3194]
  line "P1: LTC (60.0+0.60s)" [3144, 3301, 3372]
  line "P1: VLTC (2m24s+1.12s)" [3209, 3341, 3457]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3457 | 30 | 278 | 53% | 3434 | 76% |
|  |  | E1 | 3476 | 30 | 274 | 51% | 3467 | 73% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3372 | 41 | 144 | 51% | 3368 | 76% |
|  |  | E1 | 3425 | 25 | 402 | 53% | 3406 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3194 | 31 | 282 | 51% | 3183 | 62% |
|  |  | E1 | 3201 | 28 | 342 | 53% | 3181 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3382 | 27 | 354 | 51% | 3372 | 64% |
|  |  | P1 | 3341 | 35 | 214 | 52% | 3330 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3310 | 29 | 318 | 53% | 3291 | 57% |
|  |  | P1 | 3301 | 33 | 252 | 49% | 3305 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3004 | 28 | 412 | 53% | 2979 | 39% |
|  |  | P1 | 3046 | 40 | 180 | 50% | 3047 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3209 | 43 | 194 | 60% | 2977 | 39% |
|  |  | E1 | 3187 | 34 | 292 | 55% | 3033 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3144 | 50 | 150 | 62% | 2830 | 32% |
|  |  | E1 | 3121 | 42 | 214 | 62% | 2832 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2863 | 47 | 176 | 58% | 2645 | 26% |
|  |  | E1 | 2796 | 42 | 220 | 61% | 2545 | 26% |