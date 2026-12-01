# Engine: Funcomp

Author: James Coit

Home: https://github.com/Moxnar/FunComp

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.1 | 2026-10-30 | 3272<sub>(+35) | 3507<sub>(+39) | 3540<sub>(+7) |  |
| 3.0 | 2026-10-20 | 3237<sub>(+495) | 3468<sub>(+349) | 3533<sub>(+347) |  |
| 2.0 | 2026-10-03 | 2742<sub>(+274) | 3119<sub>(+314) | 3186<sub>(+266) |  |
| 1.0 | 2026-09-28 | 2468 | 2805 | 2920 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.1 | 2026-10-30 | 3324<sub>(+54) | 3483<sub>(+49) | 3532<sub>(+54) |  |
| 3.0 | 2026-10-20 | 3270<sub>(+516) | 3434<sub>(+398) | 3478<sub>(+314) |  |
| 2.0 | 2026-10-03 | 2754<sub>(+298) | 3036<sub>(+202) | 3164<sub>(+295) |  |
| 1.0 | 2026-09-28 | 2456 | 2834 | 2869 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-09-28 | 2576 | 2809 | 2966 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Funcomp+<version>&body=###%20Engine%20name%0AFuncomp%0A%0A###%20Version%0A1.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-01 05:38:48

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "2.0", "3.0", "3.1"]
  y-axis "Elo Rating" 2400 --> 3600
  line "E1: STC (8.0+0.08s)" [2468, 2742, 3237, 3272]
  line "E1: LTC (60.0+0.60s)" [2805, 3119, 3468, 3507]
  line "E1: VLTC (2m24s+1.12s)" [2920, 3186, 3533, 3540]
  line "P1: STC (8.0+0.08s)" [2456, 2754, 3270, 3324]
  line "P1: LTC (60.0+0.60s)" [2834, 3036, 3434, 3483]
  line "P1: VLTC (2m24s+1.12s)" [2869, 3164, 3478, 3532]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3540 | 31 | 246 | 50% | 3538 | 83% |
|  |  | P1 | 3532 | 36 | 182 | 52% | 3518 | 84% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3507 | 28 | 299 | 52% | 3497 | 77% |
|  |  | P1 | 3483 | 37 | 184 | 53% | 3461 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3324 | 35 | 208 | 51% | 3313 | 64% |
|  |  | E1 | 3272 | 30 | 300 | 51% | 3263 | 59% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3478 | 40 | 158 | 57% | 3425 | 75% |
|  |  | E1 | 3533 | 34 | 220 | 52% | 3513 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3434 | 43 | 140 | 57% | 3372 | 71% |
|  |  | E1 | 3468 | 34 | 224 | 54% | 3437 | 70% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3270 | 49 | 114 | 56% | 3197 | 64% |
|  |  | E1 | 3237 | 31 | 292 | 53% | 3202 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3164 | 40 | 192 | 57% | 3075 | 46% |
|  |  | E1 | 3186 | 34 | 272 | 54% | 3119 | 42% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3036 | 40 | 212 | 61% | 2830 | 43% |
|  |  | E1 | 3119 | 35 | 262 | 53% | 3039 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2754 | 45 | 168 | 51% | 2727 | 28% |
|  |  | E1 | 2742 | 34 | 302 | 57% | 2622 | 30% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2966 | 38 | 230 | 54% | 2924 | 36% |
|  |  | P1 | 2869 | 51 | 126 | 46% | 2928 | 33% |
|  |  | E1 | 2920 | 35 | 266 | 46% | 2973 | 33% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2809 | 41 | 204 | 57% | 2719 | 34% |
|  |  | P1 | 2834 | 35 | 278 | 38% | 2961 | 36% |
|  |  | E1 | 2805 | 32 | 330 | 49% | 2831 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2576 | 43 | 196 | 56% | 2510 | 25% |
|  |  | P1 | 2456 | 41 | 216 | 46% | 2520 | 25% |
|  |  | E1 | 2468 | 41 | 212 | 46% | 2514 | 22% |