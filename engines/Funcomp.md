# Engine: Funcomp

Author: James Coit

Home: https://github.com/Moxnar/FunComp

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.1 | 2026-10-30 | 3271<sub>(+35) | 3506<sub>(+39) | 3538<sub>(+6) |  |
| 3.0 | 2026-10-20 | 3236<sub>(+494) | 3467<sub>(+350) | 3532<sub>(+346) |  |
| 2.0 | 2026-10-03 | 2742<sub>(+284) | 3117<sub>(+313) | 3186<sub>(+267) |  |
| 1.0 | 2026-09-28 | 2458 | 2804 | 2919 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.1 | 2026-10-30 | 3321<sub>(+54) | 3480<sub>(+48) | 3529<sub>(+54) |  |
| 3.0 | 2026-10-20 | 3267<sub>(+517) | 3432<sub>(+400) | 3475<sub>(+313) |  |
| 2.0 | 2026-10-03 | 2750<sub>(+298) | 3032<sub>(+202) | 3162<sub>(+291) |  |
| 1.0 | 2026-09-28 | 2452 | 2830 | 2871 |  |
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

Generated: 2026-12-02 05:38:50

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "2.0", "3.0", "3.1"]
  y-axis "Elo Rating" 2400 --> 3600
  line "E1: STC (8.0+0.08s)" [2458, 2742, 3236, 3271]
  line "E1: LTC (60.0+0.60s)" [2804, 3117, 3467, 3506]
  line "E1: VLTC (2m24s+1.12s)" [2919, 3186, 3532, 3538]
  line "P1: STC (8.0+0.08s)" [2452, 2750, 3267, 3321]
  line "P1: LTC (60.0+0.60s)" [2830, 3032, 3432, 3480]
  line "P1: VLTC (2m24s+1.12s)" [2871, 3162, 3475, 3529]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3538 | 31 | 246 | 50% | 3537 | 83% |
|  |  | P1 | 3529 | 36 | 182 | 52% | 3514 | 84% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3480 | 37 | 184 | 53% | 3459 | 68% |
|  |  | E1 | 3506 | 28 | 299 | 52% | 3495 | 77% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3321 | 35 | 212 | 51% | 3310 | 65% |
|  |  | E1 | 3271 | 30 | 308 | 51% | 3263 | 59% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3475 | 40 | 158 | 57% | 3422 | 75% |
|  |  | E1 | 3532 | 34 | 220 | 52% | 3513 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3432 | 43 | 140 | 57% | 3370 | 71% |
|  |  | E1 | 3467 | 34 | 224 | 54% | 3436 | 70% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3267 | 49 | 114 | 56% | 3194 | 64% |
|  |  | E1 | 3236 | 31 | 292 | 53% | 3201 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3162 | 40 | 192 | 57% | 3073 | 46% |
|  |  | E1 | 3186 | 34 | 272 | 54% | 3119 | 42% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3032 | 40 | 212 | 61% | 2827 | 43% |
|  |  | E1 | 3117 | 35 | 262 | 53% | 3038 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2750 | 45 | 168 | 51% | 2724 | 28% |
|  |  | E1 | 2742 | 34 | 302 | 57% | 2620 | 30% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2966 | 38 | 230 | 54% | 2924 | 36% |
|  |  | P1 | 2871 | 49 | 136 | 47% | 2920 | 33% |
|  |  | E1 | 2919 | 35 | 266 | 46% | 2971 | 33% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2809 | 41 | 204 | 57% | 2719 | 34% |
|  |  | P1 | 2830 | 35 | 278 | 38% | 2958 | 36% |
|  |  | E1 | 2804 | 32 | 330 | 49% | 2830 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2576 | 43 | 196 | 56% | 2510 | 25% |
|  |  | P1 | 2452 | 41 | 216 | 46% | 2516 | 25% |
|  |  | E1 | 2458 | 40 | 224 | 46% | 2508 | 22% |