# Engine: Funcomp

Author: James Coit

Home: https://github.com/Moxnar/FunComp

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.1 | 2026-10-30 | 3225<sub>(+39) | 3456<sub>(+38) | 3488<sub>(+5) |  |
| 3.0 | 2026-10-20 | 3186<sub>(+491) | 3418<sub>(+349) | 3483<sub>(+347) |  |
| 2.0 | 2026-10-03 | 2695<sub>(+292) | 3069<sub>(+311) | 3136<sub>(+262) |  |
| 1.0 | 2026-09-28 | 2403 | 2758 | 2874 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.1 | 2026-10-30 | 3322<sub>(+48) | 3487<sub>(+47) | 3537<sub>(+54) |  |
| 3.0 | 2026-10-20 | 3274<sub>(+515) | 3440<sub>(+397) | 3483<sub>(+312) |  |
| 2.0 | 2026-10-03 | 2759<sub>(+298) | 3043<sub>(+204) | 3171<sub>(+290) |  |
| 1.0 | 2026-09-28 | 2461 | 2839 | 2881 |  |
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

Generated: 2026-12-07 06:21:36

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "2.0", "3.0", "3.1"]
  y-axis "Elo Rating" 2400 --> 3600
  line "E1: STC (8.0+0.08s)" [2403, 2695, 3186, 3225]
  line "E1: LTC (60.0+0.60s)" [2758, 3069, 3418, 3456]
  line "E1: VLTC (2m24s+1.12s)" [2874, 3136, 3483, 3488]
  line "P1: STC (8.0+0.08s)" [2461, 2759, 3274, 3322]
  line "P1: LTC (60.0+0.60s)" [2839, 3043, 3440, 3487]
  line "P1: VLTC (2m24s+1.12s)" [2881, 3171, 3483, 3537]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3488 | 31 | 250 | 50% | 3488 | 83% |
|  |  | P1 | 3537 | 36 | 182 | 52% | 3524 | 84% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3487 | 37 | 188 | 53% | 3467 | 69% |
|  |  | E1 | 3456 | 28 | 299 | 52% | 3447 | 77% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3322 | 33 | 232 | 50% | 3320 | 66% |
|  |  | E1 | 3225 | 29 | 326 | 52% | 3213 | 60% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3483 | 40 | 158 | 57% | 3429 | 75% |
|  |  | E1 | 3483 | 34 | 220 | 52% | 3463 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3440 | 43 | 140 | 57% | 3378 | 71% |
|  |  | E1 | 3418 | 34 | 224 | 54% | 3387 | 70% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3274 | 49 | 114 | 56% | 3201 | 64% |
|  |  | E1 | 3186 | 31 | 292 | 53% | 3151 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3171 | 40 | 192 | 57% | 3082 | 46% |
|  |  | E1 | 3136 | 34 | 272 | 54% | 3070 | 42% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3043 | 40 | 212 | 61% | 2836 | 43% |
|  |  | E1 | 3069 | 35 | 262 | 53% | 2989 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2759 | 45 | 168 | 51% | 2732 | 28% |
|  |  | E1 | 2695 | 34 | 302 | 57% | 2574 | 30% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2966 | 38 | 230 | 54% | 2924 | 36% |
|  |  | P1 | 2881 | 49 | 136 | 47% | 2930 | 33% |
|  |  | E1 | 2874 | 33 | 302 | 46% | 2928 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2809 | 41 | 204 | 57% | 2719 | 34% |
|  |  | P1 | 2839 | 34 | 298 | 39% | 2958 | 37% |
|  |  | E1 | 2758 | 31 | 362 | 48% | 2786 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2576 | 43 | 196 | 56% | 2510 | 25% |
|  |  | P1 | 2461 | 41 | 216 | 46% | 2526 | 25% |
|  |  | E1 | 2403 | 36 | 280 | 46% | 2448 | 23% |