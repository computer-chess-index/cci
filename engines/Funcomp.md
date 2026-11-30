# Engine: Funcomp

Author: James Coit

Home: https://github.com/Moxnar/FunComp

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.1 | 2026-10-30 | 3271<sub>(+35) | 3506<sub>(+39) | 3538<sub>(+6) |  |
| 3.0 | 2026-10-20 | 3236<sub>(+494) | 3467<sub>(+348) | 3532<sub>(+346) |  |
| 2.0 | 2026-10-03 | 2742<sub>(+278) | 3119<sub>(+311) | 3186<sub>(+269) |  |
| 1.0 | 2026-09-28 | 2464 | 2808 | 2917 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.1 | 2026-10-30 | 3322<sub>(+51) | 3484<sub>(+48) | 3534<sub>(+54) |  |
| 3.0 | 2026-10-20 | 3271<sub>(+516) | 3436<sub>(+397) | 3480<sub>(+314) |  |
| 2.0 | 2026-10-03 | 2755<sub>(+298) | 3039<sub>(+204) | 3166<sub>(+299) |  |
| 1.0 | 2026-09-28 | 2457 | 2835 | 2867 |  |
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

Generated: 2026-11-30 05:38:42

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "2.0", "3.0", "3.1"]
  y-axis "Elo Rating" 2400 --> 3600
  line "E1: STC (8.0+0.08s)" [2464, 2742, 3236, 3271]
  line "E1: LTC (60.0+0.60s)" [2808, 3119, 3467, 3506]
  line "E1: VLTC (2m24s+1.12s)" [2917, 3186, 3532, 3538]
  line "P1: STC (8.0+0.08s)" [2457, 2755, 3271, 3322]
  line "P1: LTC (60.0+0.60s)" [2835, 3039, 3436, 3484]
  line "P1: VLTC (2m24s+1.12s)" [2867, 3166, 3480, 3534]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3538 | 31 | 246 | 50% | 3537 | 83% |
|  |  | P1 | 3534 | 36 | 182 | 52% | 3519 | 84% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3506 | 28 | 299 | 52% | 3495 | 77% |
|  |  | P1 | 3484 | 37 | 184 | 53% | 3463 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3271 | 30 | 300 | 51% | 3263 | 59% |
|  |  | P1 | 3322 | 36 | 204 | 51% | 3316 | 65% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3480 | 40 | 158 | 57% | 3426 | 75% |
|  |  | E1 | 3532 | 34 | 220 | 52% | 3511 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3436 | 43 | 140 | 57% | 3375 | 71% |
|  |  | E1 | 3467 | 34 | 224 | 54% | 3436 | 70% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3271 | 49 | 114 | 56% | 3198 | 64% |
|  |  | E1 | 3236 | 31 | 292 | 53% | 3201 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3186 | 34 | 272 | 54% | 3119 | 42% |
|  |  | P1 | 3166 | 40 | 192 | 57% | 3077 | 46% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3039 | 40 | 212 | 61% | 2832 | 43% |
|  |  | E1 | 3119 | 35 | 262 | 53% | 3038 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2755 | 45 | 168 | 51% | 2730 | 28% |
|  |  | E1 | 2742 | 34 | 302 | 57% | 2622 | 30% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2966 | 38 | 230 | 54% | 2924 | 36% |
|  |  | P1 | 2867 | 54 | 114 | 45% | 2934 | 32% |
|  |  | E1 | 2917 | 36 | 258 | 46% | 2963 | 33% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2809 | 41 | 204 | 57% | 2719 | 34% |
|  |  | P1 | 2835 | 35 | 274 | 39% | 2954 | 36% |
|  |  | E1 | 2808 | 33 | 318 | 49% | 2823 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2576 | 43 | 196 | 56% | 2510 | 25% |
|  |  | P1 | 2457 | 41 | 216 | 46% | 2522 | 25% |
|  |  | E1 | 2464 | 42 | 204 | 46% | 2514 | 23% |