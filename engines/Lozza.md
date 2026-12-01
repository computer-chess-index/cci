# Engine: Lozza

Author: Colin Jenkins

Home: https://github.com/op12no2/lozza

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.0 | 2026-10-30 | 2608<sub>(-79) | 2947<sub>(-61) | 3078<sub>(-53) |  |
| 11.0 | 2026-10-14 | 2687<sub>(-56) | 3008<sub>(-23) | 3131<sub>(-4) |  |
| 10 | 2026-01-17 | 2743 | 3031 | 3135 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.0 | 2026-10-30 | 2638<sub>(-84) | 2978<sub>(-147) | 3047<sub>(-113) |  |
| 11.0 | 2026-10-14 | 2722<sub>(-70) | 3125<sub>(+58) | 3160<sub>(+105) |  |
| 10 | 2026-01-17 | 2792 | 3067 | 3055 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 10 | 2026-01-17 | 2853<sub>(+235) | 3089<sub>(+178) | 3127<sub>(+119) |  |
| 9 | 2026-01-10 | 2618<sub>(+18) | 2911<sub>(-14) | 3008<sub>(-34) |  |
| 8 | 2025-09-25 | 2600 | 2925 | 3042 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Lozza+<version>&body=###%20Engine%20name%0ALozza%0A%0A###%20Version%0A10" target="_blank">Submit new version</a>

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

Generated: 2026-12-01 05:40:18

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["10", "11.0", "11.0"]
  y-axis "Elo Rating" 2600 --> 3200
  line "E1: STC (8.0+0.08s)" [2743, 2687, 2608]
  line "E1: LTC (60.0+0.60s)" [3031, 3008, 2947]
  line "E1: VLTC (2m24s+1.12s)" [3135, 3131, 3078]
  line "P1: STC (8.0+0.08s)" [2792, 2722, 2638]
  line "P1: LTC (60.0+0.60s)" [3067, 3125, 2978]
  line "P1: VLTC (2m24s+1.12s)" [3055, 3160, 3047]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["8", "9", "10"]
  y-axis "Elo Rating" 2600 --> 3200
  line "T1: STC (8.0+0.08s)" [2600, 2618, 2853]
  line "T1: LTC (60.0+0.60s)" [2925, 2911, 3089]
  line "T1: VLTC (2m24s+1.12s)" [3042, 3008, 3127]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 11.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3047 | 33 | 258 | 52% | 3036 | 54% |
|  |  | E1 | 3078 | 27 | 378 | 49% | 3074 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2978 | 29 | 352 | 46% | 3012 | 49% |
|  |  | E1 | 2947 | 25 | 486 | 49% | 2957 | 47% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2638 | 32 | 312 | 46% | 2674 | 36% |
|  |  | E1 | 2608 | 29 | 388 | 48% | 2607 | 34% |
|  | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3160 | 38 | 186 | 52% | 3144 | 55% |
|  |  | E1 | 3131 | 33 | 250 | 48% | 3150 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3125 | 41 | 170 | 47% | 3150 | 48% |
|  |  | E1 | 3008 | 32 | 284 | 48% | 3023 | 44% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2687 | 37 | 228 | 50% | 2692 | 37% |
|  |  | P1 | 2722 | 40 | 196 | 46% | 2759 | 37% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 10 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3055 | 40 | 196 | 57% | 2982 | 46% |
|  |  | E1 | 3135 | 36 | 226 | 53% | 3078 | 53% |
|  |  | T1 | 3127 | 24 | 512 | 50% | 3123 | 50% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3031 | 34 | 258 | 49% | 3036 | 44% |
|  |  | T1 | 3089 | 23 | 536 | 51% | 3071 | 52% |
|  |  | P1 | 3067 | 39 | 184 | 46% | 3105 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2743 | 35 | 254 | 45% | 2788 | 43% |
|  |  | T1 | 2853 | 20 | 792 | 46% | 2874 | 40% |
|  |  | P1 | 2792 | 48 | 134 | 47% | 2835 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 9 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3008 | 36 | 216 | 51% | 2998 | 52% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2911 | 40 | 182 | 48% | 2928 | 46% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2618 | 49 | 128 | 50% | 2619 | 37% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 8 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3042 | 38 | 198 | 51% | 3032 | 50% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2925 | 37 | 208 | 52% | 2907 | 52% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2600 | 43 | 176 | 51% | 2591 | 30% |