# Engine: Funcomp

Author: James Coit

Home: https://github.com/Moxnar/FunComp

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.1 | 2026-10-30 | 3222<sub>(+39) | 3455<sub>(+38) | 3486<sub>(+6) |  |
| 3.0 | 2026-10-20 | 3183<sub>(+491) | 3417<sub>(+351) | 3480<sub>(+345) |  |
| 2.0 | 2026-10-03 | 2692<sub>(+282) | 3066<sub>(+311) | 3135<sub>(+262) |  |
| 1.0 | 2026-09-28 | 2410 | 2755 | 2873 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.1 | 2026-10-30 | 3316<sub>(+50) | 3479<sub>(+47) | 3528<sub>(+53) |  |
| 3.0 | 2026-10-20 | 3266<sub>(+515) | 3432<sub>(+399) | 3475<sub>(+313) |  |
| 2.0 | 2026-10-03 | 2751<sub>(+298) | 3033<sub>(+203) | 3162<sub>(+291) |  |
| 1.0 | 2026-09-28 | 2453 | 2830 | 2871 |  |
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

Generated: 2026-12-06 08:53:52

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "2.0", "3.0", "3.1"]
  y-axis "Elo Rating" 2400 --> 3600
  line "E1: STC (8.0+0.08s)" [2410, 2692, 3183, 3222]
  line "E1: LTC (60.0+0.60s)" [2755, 3066, 3417, 3455]
  line "E1: VLTC (2m24s+1.12s)" [2873, 3135, 3480, 3486]
  line "P1: STC (8.0+0.08s)" [2453, 2751, 3266, 3316]
  line "P1: LTC (60.0+0.60s)" [2830, 3033, 3432, 3479]
  line "P1: VLTC (2m24s+1.12s)" [2871, 3162, 3475, 3528]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3486 | 31 | 250 | 50% | 3486 | 83% |
|  |  | P1 | 3528 | 36 | 182 | 52% | 3514 | 84% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3455 | 28 | 299 | 52% | 3444 | 77% |
|  |  | P1 | 3479 | 37 | 188 | 53% | 3457 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3316 | 34 | 228 | 51% | 3310 | 65% |
|  |  | E1 | 3222 | 29 | 322 | 51% | 3210 | 61% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3475 | 40 | 158 | 57% | 3421 | 75% |
|  |  | E1 | 3480 | 34 | 220 | 52% | 3460 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3432 | 43 | 140 | 57% | 3370 | 71% |
|  |  | E1 | 3417 | 34 | 224 | 54% | 3384 | 70% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3266 | 49 | 114 | 56% | 3193 | 64% |
|  |  | E1 | 3183 | 31 | 292 | 53% | 3150 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3162 | 40 | 192 | 57% | 3073 | 46% |
|  |  | E1 | 3135 | 34 | 272 | 54% | 3067 | 42% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3033 | 40 | 212 | 61% | 2827 | 43% |
|  |  | E1 | 3066 | 35 | 262 | 53% | 2986 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2751 | 45 | 168 | 51% | 2724 | 28% |
|  |  | E1 | 2692 | 34 | 302 | 57% | 2572 | 30% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2966 | 38 | 230 | 54% | 2924 | 36% |
|  |  | P1 | 2871 | 49 | 136 | 47% | 2920 | 33% |
|  |  | E1 | 2873 | 33 | 298 | 47% | 2917 | 33% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2809 | 41 | 204 | 57% | 2719 | 34% |
|  |  | P1 | 2830 | 34 | 298 | 39% | 2948 | 37% |
|  |  | E1 | 2755 | 31 | 354 | 49% | 2777 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2576 | 43 | 196 | 56% | 2510 | 25% |
|  |  | P1 | 2453 | 41 | 216 | 46% | 2518 | 25% |
|  |  | E1 | 2410 | 36 | 268 | 47% | 2449 | 23% |