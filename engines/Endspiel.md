# Engine: Endspiel

Author: Thilo Horstmann

Home: https://github.com/thilo11/endspiel

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-11-24 | 2966<sub>(+18) | 3299<sub>(-7) | 3355<sub>(+25) |  |
| 2.3.0 | 2026-11-12 | 2948<sub>(-30) | 3306<sub>(+19) | 3330<sub>(-25) |  |
| 2.2.0 | 2026-10-30 | 2978 | 3287 | 3355 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.4.0 | 2026-11-24 | 3056<sub>(-6) | 3259<sub>(-58) | 3421<sub>(+49) |  |
| 2.3.0 | 2026-11-12 | 3062<sub>(-36) | 3317<sub>(-32) | 3372<sub>(0) |  |
| 2.2.0 | 2026-10-30 | 3098 | 3349 | 3372 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.2.0 | 2026-10-30 | 3098 | 3349 | 3372 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Endspiel+<version>&body=###%20Engine%20name%0AEndspiel%0A%0A###%20Version%0A2.4.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 05:39:17

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.2.0", "2.3.0", "2.4.0"]
  y-axis "Elo Rating" 2900 --> 3500
  line "E1: STC (8.0+0.08s)" [2978, 2948, 2966]
  line "E1: LTC (60.0+0.60s)" [3287, 3306, 3299]
  line "E1: VLTC (2m24s+1.12s)" [3355, 3330, 3355]
  line "P1: STC (8.0+0.08s)" [3098, 3062, 3056]
  line "P1: LTC (60.0+0.60s)" [3349, 3317, 3259]
  line "P1: VLTC (2m24s+1.12s)" [3372, 3372, 3421]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3421 | 45 | 124 | 50% | 3425 | 72% |
|  |  | E1 | 3355 | 28 | 310 | 49% | 3363 | 80% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3259 | 48 | 108 | 50% | 3255 | 73% |
|  |  | E1 | 3299 | 30 | 284 | 50% | 3301 | 67% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3056 | 45 | 132 | 50% | 3054 | 60% |
|  |  | E1 | 2966 | 34 | 244 | 50% | 2965 | 52% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3372 | 45 | 140 | 59% | 3189 | 61% |
|  |  | E1 | 3330 | 36 | 208 | 54% | 3260 | 65% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3317 | 45 | 136 | 54% | 3200 | 61% |
|  |  | E1 | 3306 | 32 | 269 | 55% | 3251 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3062 | 38 | 210 | 56% | 2989 | 46% |
|  |  | E1 | 2948 | 35 | 252 | 50% | 2947 | 46% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3372 | 116 | 16 | 50% | 3370 | 88% |
|  |  | E1 | 3355 | 41 | 148 | 50% | 3353 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3287 | 34 | 224 | 52% | 3272 | 64% |
|  |  | P1 | 3349 | 75 | 44 | 52% | 3335 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2978 | 36 | 208 | 48% | 2990 | 54% |
|  |  | P1 | 3098 | 49 | 108 | 50% | 3094 | 61% |