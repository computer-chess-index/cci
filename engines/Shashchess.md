# Engine: Shashchess

Author: Andrea Manzo

Home: https://github.com/amchess/ShashChess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 42.1 | 2026-11-08 | 3576<sub>(+11) | 3690<sub>(-12) | 3704<sub>(-7) |  |
| 42 | 2026-11-05 | 3565<sub>(+28) | 3702<sub>(+25) | 3711<sub>(+9) |  |
| 41.2 | 2026-03-31 | 3537 | 3677 | 3702 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 42.1 | 2026-11-08 | 3571<sub>(-44) | 3692<sub>(+58) | 3700<sub>(+9) |  |
| 42 | 2026-11-05 | 3615<sub>(+97) | 3634<sub>(+16) | 3691<sub>(+34) |  |
| 41.2 | 2026-03-31 | 3518 | 3618 | 3657 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 41.2 | 2026-03-31 | 3514<sub>(-8) | 3605<sub>(+3) | 3621<sub>(+10) |  |
| 41 | 2026-03-05 | 3522 | 3602 | 3611 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Shashchess+<version>&body=###%20Engine%20name%0AShashchess%0A%0A###%20Version%0A41.2" target="_blank">Submit new version</a>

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

Generated: 2026-12-04 05:43:36

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["41.2", "42", "42.1"]
  y-axis "Elo Rating" 3500 --> 3800
  line "E1: STC (8.0+0.08s)" [3537, 3565, 3576]
  line "E1: LTC (60.0+0.60s)" [3677, 3702, 3690]
  line "E1: VLTC (2m24s+1.12s)" [3702, 3711, 3704]
  line "P1: STC (8.0+0.08s)" [3518, 3615, 3571]
  line "P1: LTC (60.0+0.60s)" [3618, 3634, 3692]
  line "P1: VLTC (2m24s+1.12s)" [3657, 3691, 3700]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["41", "41.2"]
  y-axis "Elo Rating" 3500 --> 3700
  line "T1: STC (8.0+0.08s)" [3522, 3514]
  line "T1: LTC (60.0+0.60s)" [3602, 3605]
  line "T1: VLTC (2m24s+1.12s)" [3611, 3621]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 42.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3700 | 50 | 88 | 52% | 3686 | 93% |
|  |  | E1 | 3704 | 23 | 420 | 53% | 3684 | 89% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3692 | 44 | 116 | 53% | 3673 | 90% |
|  |  | E1 | 3690 | 22 | 452 | 51% | 3686 | 94% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3571 | 43 | 124 | 49% | 3576 | 84% |
|  |  | E1 | 3576 | 28 | 300 | 52% | 3561 | 80% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 42 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3691 | 58 | 64 | 52% | 3676 | 95% |
|  |  | E1 | 3711 | 41 | 140 | 54% | 3684 | 85% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3634 | 64 | 52 | 51% | 3627 | 98% |
|  |  | E1 | 3702 | 38 | 152 | 53% | 3683 | 91% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3565 | 34 | 204 | 50% | 3568 | 82% |
|  |  | P1 | 3615 | 44 | 116 | 47% | 3636 | 87% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 41.2 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3621 | 32 | 228 | 55% | 3586 | 86% |
|  |  | P1 | 3657 | 42 | 158 | 64% | 3422 | 70% |
|  |  | E1 | 3702 | 32 | 252 | 60% | 3567 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3605 | 30 | 244 | 52% | 3587 | 90% |
|  |  | P1 | 3618 | 32 | 274 | 64% | 3309 | 71% |
|  |  | E1 | 3677 | 30 | 280 | 58% | 3517 | 79% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3514 | 19 | 626 | 51% | 3509 | 83% |
|  |  | P1 | 3518 | 33 | 212 | 48% | 3526 | 82% |
|  |  | E1 | 3537 | 28 | 316 | 47% | 3553 | 76% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 41 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3611 | 34 | 198 | 56% | 3565 | 84% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3602 | 39 | 156 | 54% | 3567 | 87% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3522 | 26 | 358 | 51% | 3509 | 78% |