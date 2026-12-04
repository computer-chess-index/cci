# Engine: Zevra

Author: Oleg Smirnov

Home: https://github.com/sovaz1997/Zevra2

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7 | 2026-08-30 | 2572<sub>(+376) | 2909<sub>(+464) | 3046<sub>(+391) |  |
| 2.5 | 2021-09-20 | 2196 | 2445 | 2655 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7 | 2026-08-30 | 2604<sub>(+483) | 2967<sub>(+499) | 3042<sub>(+508) |  |
| 2.5 | 2021-09-20 | 2121 | 2468 | 2534 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.7 | 2026-08-30 | 2566<sub>(+338) | 2939<sub>(+440) | 3042<sub>(+473) |  |
| 2.5 | 2021-09-20 | 2228 | 2499 | 2569 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Zevra+<version>&body=###%20Engine%20name%0AZevra%0A%0A###%20Version%0A2.7" target="_blank">Submit new version</a>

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

Generated: 2026-12-04 05:45:38

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.5", "2.7"]
  y-axis "Elo Rating" 2100 --> 3100
  line "E1: STC (8.0+0.08s)" [2196, 2572]
  line "E1: LTC (60.0+0.60s)" [2445, 2909]
  line "E1: VLTC (2m24s+1.12s)" [2655, 3046]
  line "P1: STC (8.0+0.08s)" [2121, 2604]
  line "P1: LTC (60.0+0.60s)" [2468, 2967]
  line "P1: VLTC (2m24s+1.12s)" [2534, 3042]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.5", "2.7"]
  y-axis "Elo Rating" 2200 --> 3100
  line "T1: STC (8.0+0.08s)" [2228, 2566]
  line "T1: LTC (60.0+0.60s)" [2499, 2939]
  line "T1: VLTC (2m24s+1.12s)" [2569, 3042]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.7 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3042 | 32 | 284 | 50% | 3043 | 48% |
|  |  | T1 | 3042 | 30 | 304 | 50% | 3040 | 54% |
|  |  | E1 | 3046 | 24 | 496 | 49% | 3059 | 50% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2909 | 25 | 482 | 47% | 2940 | 46% |
|  |  | P1 | 2967 | 29 | 366 | 51% | 2955 | 43% |
|  |  | T1 | 2939 | 32 | 296 | 53% | 2915 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2572 | 26 | 480 | 50% | 2569 | 29% |
|  |  | P1 | 2604 | 29 | 396 | 47% | 2630 | 36% |
|  |  | T1 | 2566 | 35 | 268 | 51% | 2560 | 30% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2534 | 64 | 96 | 49% | 2504 | 24% |
|  |  | T1 | 2569 | 33 | 316 | 52% | 2526 | 29% |
|  |  | E1 | 2655 | 47 | 154 | 45% | 2699 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2445 | 39 | 240 | 57% | 2373 | 23% |
|  |  | P1 | 2468 | 54 | 116 | 48% | 2483 | 28% |
|  |  | T1 | 2499 | 14 | 1812 | 51% | 2488 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2196 | 48 | 164 | 49% | 2228 | 21% |
|  |  | P1 | 2121 | 48 | 164 | 52% | 2120 | 21% |
|  |  | T1 | 2228 | 14 | 1898 | 51% | 2214 | 23% |