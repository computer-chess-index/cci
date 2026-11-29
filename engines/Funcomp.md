# Engine: Funcomp

Author: James Coit

Home: https://github.com/Moxnar/FunComp

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.1 | 2026-10-30 | 3271<sub>(+35) | 3503<sub>(+36) | 3537<sub>(+7) |  |
| 3.0 | 2026-10-20 | 3236<sub>(+495) | 3467<sub>(+350) | 3530<sub>(+344) |  |
| 2.0 | 2026-10-03 | 2741<sub>(+280) | 3117<sub>(+310) | 3186<sub>(+274) |  |
| 1.0 | 2026-09-28 | 2461 | 2807 | 2912 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.1 | 2026-10-30 | 3320<sub>(+52) | 3482<sub>(+48) | 3532<sub>(+54) |  |
| 3.0 | 2026-10-20 | 3268<sub>(+515) | 3434<sub>(+399) | 3478<sub>(+315) |  |
| 2.0 | 2026-10-03 | 2753<sub>(+299) | 3035<sub>(+203) | 3163<sub>(+302) |  |
| 1.0 | 2026-09-28 | 2454 | 2832 | 2861 |  |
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

Generated: 2026-11-29 05:38:40

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "2.0", "3.0", "3.1"]
  y-axis "Elo Rating" 2400 --> 3600
  line "E1: STC (8.0+0.08s)" [2461, 2741, 3236, 3271]
  line "E1: LTC (60.0+0.60s)" [2807, 3117, 3467, 3503]
  line "E1: VLTC (2m24s+1.12s)" [2912, 3186, 3530, 3537]
  line "P1: STC (8.0+0.08s)" [2454, 2753, 3268, 3320]
  line "P1: LTC (60.0+0.60s)" [2832, 3035, 3434, 3482]
  line "P1: VLTC (2m24s+1.12s)" [2861, 3163, 3478, 3532]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3532 | 36 | 182 | 52% | 3518 | 84% |
|  |  | E1 | 3537 | 31 | 246 | 50% | 3537 | 83% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3482 | 37 | 184 | 53% | 3460 | 68% |
|  |  | E1 | 3503 | 29 | 291 | 51% | 3495 | 77% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3320 | 36 | 204 | 51% | 3313 | 65% |
|  |  | E1 | 3271 | 30 | 300 | 51% | 3262 | 59% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3478 | 40 | 158 | 57% | 3424 | 75% |
|  |  | E1 | 3530 | 34 | 220 | 52% | 3511 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3434 | 43 | 140 | 57% | 3372 | 71% |
|  |  | E1 | 3467 | 34 | 224 | 54% | 3434 | 70% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3268 | 49 | 114 | 56% | 3195 | 64% |
|  |  | E1 | 3236 | 31 | 292 | 53% | 3201 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3163 | 40 | 192 | 57% | 3074 | 46% |
|  |  | E1 | 3186 | 34 | 272 | 54% | 3119 | 42% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3035 | 40 | 212 | 61% | 2828 | 43% |
|  |  | E1 | 3117 | 35 | 262 | 53% | 3038 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2753 | 45 | 168 | 51% | 2727 | 28% |
|  |  | E1 | 2741 | 34 | 302 | 57% | 2620 | 30% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2966 | 38 | 230 | 54% | 2924 | 36% |
|  |  | P1 | 2861 | 55 | 112 | 45% | 2932 | 32% |
|  |  | E1 | 2912 | 37 | 246 | 46% | 2965 | 33% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2832 | 35 | 274 | 39% | 2951 | 36% |
|  |  | E1 | 2807 | 33 | 318 | 49% | 2822 | 30% |
|  |  | T1 | 2809 | 41 | 204 | 57% | 2719 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2454 | 41 | 216 | 46% | 2519 | 25% |
|  |  | E1 | 2461 | 44 | 188 | 45% | 2519 | 21% |
|  |  | T1 | 2576 | 43 | 196 | 56% | 2510 | 25% |