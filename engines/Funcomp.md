# Engine: Funcomp

Author: James Coit

Home: https://github.com/Moxnar/FunComp

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.1 | 2026-10-30 | 3224<sub>(+38) | 3456<sub>(+38) | 3488<sub>(+6) |  |
| 3.0 | 2026-10-20 | 3186<sub>(+491) | 3418<sub>(+351) | 3482<sub>(+346) |  |
| 2.0 | 2026-10-03 | 2695<sub>(+283) | 3067<sub>(+310) | 3136<sub>(+259) |  |
| 1.0 | 2026-09-28 | 2412 | 2757 | 2877 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.1 | 2026-10-30 | 3324<sub>(+54) | 3484<sub>(+47) | 3534<sub>(+54) |  |
| 3.0 | 2026-10-20 | 3270<sub>(+513) | 3437<sub>(+399) | 3480<sub>(+313) |  |
| 2.0 | 2026-10-03 | 2757<sub>(+299) | 3038<sub>(+203) | 3167<sub>(+290) |  |
| 1.0 | 2026-09-28 | 2458 | 2835 | 2877 |  |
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

Generated: 2026-12-05 05:38:50

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "2.0", "3.0", "3.1"]
  y-axis "Elo Rating" 2400 --> 3600
  line "E1: STC (8.0+0.08s)" [2412, 2695, 3186, 3224]
  line "E1: LTC (60.0+0.60s)" [2757, 3067, 3418, 3456]
  line "E1: VLTC (2m24s+1.12s)" [2877, 3136, 3482, 3488]
  line "P1: STC (8.0+0.08s)" [2458, 2757, 3270, 3324]
  line "P1: LTC (60.0+0.60s)" [2835, 3038, 3437, 3484]
  line "P1: VLTC (2m24s+1.12s)" [2877, 3167, 3480, 3534]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3534 | 36 | 182 | 52% | 3519 | 84% |
|  |  | E1 | 3488 | 31 | 246 | 50% | 3487 | 83% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3484 | 37 | 184 | 53% | 3463 | 68% |
|  |  | E1 | 3456 | 28 | 299 | 52% | 3445 | 77% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3324 | 34 | 224 | 51% | 3316 | 66% |
|  |  | E1 | 3224 | 29 | 318 | 51% | 3213 | 60% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3482 | 34 | 220 | 52% | 3461 | 70% |
|  |  | P1 | 3480 | 40 | 158 | 57% | 3426 | 75% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3418 | 34 | 224 | 54% | 3386 | 70% |
|  |  | P1 | 3437 | 43 | 140 | 57% | 3375 | 71% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3270 | 49 | 114 | 56% | 3197 | 64% |
|  |  | E1 | 3186 | 31 | 292 | 53% | 3151 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3167 | 40 | 192 | 57% | 3078 | 46% |
|  |  | E1 | 3136 | 34 | 272 | 54% | 3069 | 42% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3038 | 40 | 212 | 61% | 2832 | 43% |
|  |  | E1 | 3067 | 35 | 262 | 53% | 2988 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2757 | 45 | 168 | 51% | 2730 | 28% |
|  |  | E1 | 2695 | 34 | 302 | 57% | 2574 | 30% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2877 | 34 | 290 | 47% | 2920 | 32% |
|  |  | T1 | 2966 | 38 | 230 | 54% | 2924 | 36% |
|  |  | P1 | 2877 | 49 | 136 | 47% | 2925 | 33% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2757 | 31 | 354 | 49% | 2778 | 30% |
|  |  | T1 | 2809 | 41 | 204 | 57% | 2719 | 34% |
|  |  | P1 | 2835 | 34 | 298 | 39% | 2954 | 37% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2412 | 36 | 268 | 47% | 2450 | 23% |
|  |  | T1 | 2576 | 43 | 196 | 56% | 2510 | 25% |
|  |  | P1 | 2458 | 41 | 216 | 46% | 2523 | 25% |