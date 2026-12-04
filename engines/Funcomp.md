# Engine: Funcomp

Author: James Coit

Home: https://github.com/Moxnar/FunComp

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.1 | 2026-10-30 | 3268<sub>(+36) | 3502<sub>(+38) | 3534<sub>(+5) |  |
| 3.0 | 2026-10-20 | 3232<sub>(+493) | 3464<sub>(+351) | 3529<sub>(+347) |  |
| 2.0 | 2026-10-03 | 2739<sub>(+282) | 3113<sub>(+309) | 3182<sub>(+259) |  |
| 1.0 | 2026-09-28 | 2457 | 2804 | 2923 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.1 | 2026-10-30 | 3322<sub>(+54) | 3482<sub>(+48) | 3530<sub>(+54) |  |
| 3.0 | 2026-10-20 | 3268<sub>(+514) | 3434<sub>(+399) | 3476<sub>(+312) |  |
| 2.0 | 2026-10-03 | 2754<sub>(+298) | 3035<sub>(+203) | 3164<sub>(+290) |  |
| 1.0 | 2026-09-28 | 2456 | 2832 | 2874 |  |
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

Generated: 2026-12-04 05:38:51

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "2.0", "3.0", "3.1"]
  y-axis "Elo Rating" 2400 --> 3600
  line "E1: STC (8.0+0.08s)" [2457, 2739, 3232, 3268]
  line "E1: LTC (60.0+0.60s)" [2804, 3113, 3464, 3502]
  line "E1: VLTC (2m24s+1.12s)" [2923, 3182, 3529, 3534]
  line "P1: STC (8.0+0.08s)" [2456, 2754, 3268, 3322]
  line "P1: LTC (60.0+0.60s)" [2832, 3035, 3434, 3482]
  line "P1: VLTC (2m24s+1.12s)" [2874, 3164, 3476, 3530]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3530 | 36 | 182 | 52% | 3517 | 84% |
|  |  | E1 | 3534 | 31 | 246 | 50% | 3534 | 83% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3502 | 28 | 299 | 52% | 3492 | 77% |
|  |  | P1 | 3482 | 37 | 184 | 53% | 3460 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3268 | 29 | 314 | 51% | 3259 | 60% |
|  |  | P1 | 3322 | 34 | 220 | 51% | 3313 | 65% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3476 | 40 | 158 | 57% | 3424 | 75% |
|  |  | E1 | 3529 | 34 | 220 | 52% | 3509 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3434 | 43 | 140 | 57% | 3372 | 71% |
|  |  | E1 | 3464 | 34 | 224 | 54% | 3433 | 70% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3268 | 49 | 114 | 56% | 3195 | 64% |
|  |  | E1 | 3232 | 31 | 292 | 53% | 3197 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3182 | 34 | 272 | 54% | 3114 | 42% |
|  |  | P1 | 3164 | 40 | 192 | 57% | 3075 | 46% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3113 | 35 | 262 | 53% | 3033 | 39% |
|  |  | P1 | 3035 | 40 | 212 | 61% | 2830 | 43% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2754 | 45 | 168 | 51% | 2727 | 28% |
|  |  | E1 | 2739 | 34 | 302 | 57% | 2619 | 30% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2966 | 38 | 230 | 54% | 2924 | 36% |
|  |  | P1 | 2874 | 49 | 136 | 47% | 2923 | 33% |
|  |  | E1 | 2923 | 34 | 290 | 47% | 2966 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2809 | 41 | 204 | 57% | 2719 | 34% |
|  |  | P1 | 2832 | 34 | 298 | 39% | 2952 | 37% |
|  |  | E1 | 2804 | 31 | 350 | 49% | 2823 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2576 | 43 | 196 | 56% | 2510 | 25% |
|  |  | P1 | 2456 | 41 | 216 | 46% | 2520 | 25% |
|  |  | E1 | 2457 | 36 | 268 | 47% | 2495 | 23% |