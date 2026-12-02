# Engine: Pawnstar

Author: Jonny Reckless

Home: https://github.com/jonny-reckless/pawnstar

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.3.1 | 2026-11-09 | 2789<sub>(-61) | 3143<sub>(+2) | 3243<sub>(+25) |  |
| 2.3.0 | 2026-11-08 | 2850<sub>(+50) | 3141<sub>(-3) | 3218<sub>(+6) |  |
| 2.2.0 | 2026-11-07 | 2800<sub>(+5) | 3144<sub>(+16) | 3212<sub>(-28) |  |
| 2.1.0 | 2026-10-31 | 2795<sub>(-18) | 3128<sub>(-42) | 3240<sub>(+42) |  |
| 1.0.0 | 2026-10-15 | 2813<sub>(+79) | 3170<sub>(+81) | 3198<sub>(+8) |  |
| 0.13.593 | 2026-06-30 | 2734 | 3089 | 3190 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.3.1 | 2026-11-09 | 2804<sub>(-30) | 3173<sub>(+22) | 3225<sub>(-3) |  |
| 2.3.0 | 2026-11-08 | 2834<sub>(+17) | 3151<sub>(-16) | 3228<sub>(+15) |  |
| 2.2.0 | 2026-11-07 | 2817<sub>(-6) | 3167<sub>(0) | 3213<sub>(-8) |  |
| 2.1.0 | 2026-10-31 | 2823<sub>(-42) | 3167<sub>(+15) | 3221<sub>(-19) |  |
| 1.0.0 | 2026-10-15 | 2865<sub>(+73) | 3152<sub>(-14) | 3240<sub>(+66) |  |
| 0.13.593 | 2026-06-30 | 2792 | 3166 | 3174 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.13.593 | 2026-06-30 | 2831 | 3125 | 3200 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Pawnstar+<version>&body=###%20Engine%20name%0APawnstar%0A%0A###%20Version%0A0.13.593" target="_blank">Submit new version</a>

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

Generated: 2026-12-02 05:41:31

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.13.593", "1.0.0", "2.1.0", "2.2.0", "2.3.0", "2.3.1"]
  y-axis "Elo Rating" 2700 --> 3300
  line "E1: STC (8.0+0.08s)" [2734, 2813, 2795, 2800, 2850, 2789]
  line "E1: LTC (60.0+0.60s)" [3089, 3170, 3128, 3144, 3141, 3143]
  line "E1: VLTC (2m24s+1.12s)" [3190, 3198, 3240, 3212, 3218, 3243]
  line "P1: STC (8.0+0.08s)" [2792, 2865, 2823, 2817, 2834, 2804]
  line "P1: LTC (60.0+0.60s)" [3166, 3152, 3167, 3167, 3151, 3173]
  line "P1: VLTC (2m24s+1.12s)" [3174, 3240, 3221, 3213, 3228, 3225]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3225 | 35 | 216 | 49% | 3236 | 59% |
|  |  | E1 | 3243 | 29 | 320 | 51% | 3232 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3173 | 34 | 228 | 48% | 3185 | 61% |
|  |  | E1 | 3143 | 28 | 352 | 52% | 3127 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2789 | 28 | 426 | 47% | 2817 | 36% |
|  |  | P1 | 2804 | 40 | 200 | 49% | 2822 | 37% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3228 | 43 | 144 | 48% | 3241 | 59% |
|  |  | E1 | 3218 | 35 | 216 | 49% | 3228 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3151 | 36 | 202 | 52% | 3132 | 59% |
|  |  | E1 | 3141 | 30 | 302 | 46% | 3170 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2834 | 32 | 290 | 46% | 2865 | 41% |
|  |  | E1 | 2850 | 30 | 332 | 48% | 2870 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3212 | 32 | 262 | 51% | 3208 | 57% |
|  |  | P1 | 3213 | 38 | 178 | 53% | 3194 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3167 | 48 | 116 | 48% | 3182 | 60% |
|  |  | E1 | 3144 | 32 | 280 | 53% | 3123 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2817 | 50 | 126 | 51% | 2805 | 36% |
|  |  | E1 | 2800 | 32 | 292 | 53% | 2773 | 43% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3221 | 34 | 232 | 47% | 3240 | 64% |
|  |  | E1 | 3240 | 28 | 340 | 53% | 3218 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3167 | 41 | 152 | 49% | 3174 | 63% |
|  |  | E1 | 3128 | 29 | 344 | 54% | 3097 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2823 | 38 | 212 | 45% | 2869 | 40% |
|  |  | E1 | 2795 | 37 | 228 | 49% | 2803 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3240 | 40 | 160 | 50% | 3243 | 66% |
|  |  | E1 | 3198 | 34 | 232 | 50% | 3195 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3152 | 39 | 180 | 50% | 3150 | 58% |
|  |  | E1 | 3170 | 32 | 276 | 51% | 3162 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2865 | 39 | 198 | 52% | 2846 | 45% |
|  |  | E1 | 2813 | 28 | 394 | 47% | 2839 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.13.593 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3200 | 26 | 432 | 50% | 3189 | 53% |
|  |  | P1 | 3174 | 35 | 220 | 46% | 3204 | 56% |
|  |  | E1 | 3190 | 30 | 312 | 47% | 3210 | 51% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3125 | 26 | 450 | 52% | 3089 | 48% |
|  |  | P1 | 3166 | 34 | 248 | 52% | 3147 | 49% |
|  |  | E1 | 3089 | 31 | 300 | 48% | 3108 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2792 | 41 | 192 | 46% | 2828 | 35% |
|  |  | E1 | 2734 | 30 | 382 | 46% | 2772 | 31% |
|  |  | T1 | 2831 | 28 | 436 | 49% | 2822 | 32% |