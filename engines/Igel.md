# Engine: Igel

Author: Volodymyr Shcherbyna

Home: https://github.com/vshcherbyna/igel

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.9.0 | 2026-11-29 | 3398<sub>(-104) | 3603<sub>(-38) | 3617<sub>(-31) |  |
| 3.9.0 | 2026-11-29 | 3502<sub>(+217) | 3641<sub>(+108) | 3648<sub>(+64) |  |
| 3.8.0 | 2026-10-18 | 3285<sub>(+72) | 3533<sub>(+41) | 3584<sub>(+43) |  |
| 3.7.0 | 2026-08-27 | 3213 | 3492 | 3541 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.9.0 | 2026-11-29 | 3422<sub>(+35) | 3571<sub>(+26) | 3595<sub>(-1) |  |
| 3.8.0 | 2026-10-18 | 3387<sub>(+88) | 3545<sub>(+11) | 3596<sub>(+23) |  |
| 3.7.0 | 2026-08-27 | 3299 | 3534 | 3573 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.7.0 | 2026-08-27 | 3295<sub>(+106) | 3492<sub>(+72) | 3538<sub>(+67) |  |
| 3.6.0 | 2024-12-28 | 3189<sub>(+15) | 3420<sub>(+4) | 3471<sub>(+19) |  |
| 3.5.0 | 2023-06-22 | 3174 | 3416 | 3452 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Igel+<version>&body=###%20Engine%20name%0AIgel%0A%0A###%20Version%0A3.7.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 09:04:22

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.7.0", "3.8.0", "3.9.0", "3.9.0"]
  y-axis "Elo Rating" 3200 --> 3700
  line "E1: STC (8.0+0.08s)" [3213, 3285, 3398, 3502]
  line "E1: LTC (60.0+0.60s)" [3492, 3533, 3603, 3641]
  line "E1: VLTC (2m24s+1.12s)" [3541, 3584, 3617, 3648]
  line "P1: STC (8.0+0.08s)" [3299, 3387, 3422]
  line "P1: LTC (60.0+0.60s)" [3534, 3545, 3571]
  line "P1: VLTC (2m24s+1.12s)" [3573, 3596, 3595]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.5.0", "3.6.0", "3.7.0"]
  y-axis "Elo Rating" 3100 --> 3600
  line "T1: STC (8.0+0.08s)" [3174, 3189, 3295]
  line "T1: LTC (60.0+0.60s)" [3416, 3420, 3492]
  line "T1: VLTC (2m24s+1.12s)" [3452, 3471, 3538]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3617 | 39 | 148 | 50% | 3618 | 86% |
|  |  | E1 | 3648 | 98 | 24 | 48% | 3664 | 79% |
|  |  | P1 | 3595 | 128 | 12 | 50% | 3595 | 100% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3603 | 74 | 40 | 53% | 3587 | 90% |
|  |  | P1 | 3551 | 129 | 12 | 50% | 3551 | 100% |
|  |  | E1 | 3641 | 105 | 20 | 53% | 3625 | 85% |
|  |  | P1 | 3571 | 74 | 40 | 53% | 3555 | 90% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3420 | 77 | 40 | 51% | 3413 | 78% |
|  |  | E1 | 3502 | 55 | 80 | 54% | 3467 | 76% |
|  |  | P1 | 3422 | 43 | 132 | 52% | 3409 | 73% |
|  |  | E1 | 3398 | 26 | 364 | 48% | 3413 | 76% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3596 | 39 | 144 | 51% | 3587 | 92% |
|  |  | E1 | 3584 | 30 | 252 | 51% | 3576 | 88% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3545 | 37 | 168 | 49% | 3555 | 85% |
|  |  | E1 | 3533 | 28 | 304 | 51% | 3528 | 79% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3387 | 33 | 228 | 51% | 3379 | 69% |
|  |  | E1 | 3285 | 27 | 350 | 49% | 3289 | 69% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3538 | 28 | 282 | 51% | 3529 | 87% |
|  |  | P1 | 3573 | 38 | 154 | 51% | 3565 | 88% |
|  |  | E1 | 3541 | 32 | 220 | 49% | 3548 | 86% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3534 | 35 | 200 | 52% | 3522 | 78% |
|  |  | E1 | 3492 | 30 | 268 | 50% | 3494 | 79% |
|  |  | T1 | 3492 | 30 | 260 | 49% | 3497 | 80% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3299 | 32 | 246 | 50% | 3299 | 71% |
|  |  | E1 | 3213 | 26 | 380 | 47% | 3233 | 65% |
|  |  | T1 | 3295 | 32 | 248 | 50% | 3298 | 71% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3471 | 12 | 1674 | 50% | 3474 | 82% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3420 | 12 | 1616 | 50% | 3417 | 76% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3189 | 12 | 1708 | 49% | 3198 | 63% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3452 | 17 | 800 | 50% | 3449 | 78% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3416 | 17 | 828 | 49% | 3418 | 78% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3174 | 18 | 872 | 52% | 3133 | 58% |