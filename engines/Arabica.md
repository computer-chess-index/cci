# Engine: Arabica

Author: Genio Mo

Home: https://github.com/geniomdev/arabica-chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4.14 | 2026-11-27 | 3013<sub>(+90) | 3285<sub>(+42) | 3370<sub>(+41) |  |
| 0.4.12 | 2026-11-26 | 2923<sub>(+119) | 3243<sub>(+97) | 3329<sub>(+69) |  |
| 0.4.7 | 2026-11-11 | 2804<sub>(-18) | 3146<sub>(-9) | 3260<sub>(-10) |  |
| 0.4.1 | 2026-11-01 | 2822<sub>(+63) | 3155<sub>(-15) | 3270<sub>(+79) |  |
| 0.3.2 | 2026-10-27 | 2759 | 3170 | 3191 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4.14 | 2026-11-27 | 3009<sub>(+48) | 3294<sub>(+53) | 3363<sub>(+57) |  |
| 0.4.12 | 2026-11-26 | 2961<sub>(+80) | 3241<sub>(+12) | 3306<sub>(+13) |  |
| 0.4.7 | 2026-11-11 | 2881<sub>(+65) | 3229<sub>(+43) | 3293<sub>(+50) |  |
| 0.4.1 | 2026-11-01 | 2816<sub>(+62) | 3186<sub>(+63) | 3243<sub>(+8) |  |
| 0.3.2 | 2026-10-27 | 2754 | 3123 | 3235 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.3.2 | 2026-10-27 | 2754 | 3123 | 3235 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Arabica+<version>&body=###%20Engine%20name%0AArabica%0A%0A###%20Version%0A0.4.14" target="_blank">Submit new version</a>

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

Generated: 2026-12-02 05:35:51

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.3.2", "0.4.1", "0.4.7", "0.4.12", "0.4.14"]
  y-axis "Elo Rating" 2700 --> 3400
  line "E1: STC (8.0+0.08s)" [2759, 2822, 2804, 2923, 3013]
  line "E1: LTC (60.0+0.60s)" [3170, 3155, 3146, 3243, 3285]
  line "E1: VLTC (2m24s+1.12s)" [3191, 3270, 3260, 3329, 3370]
  line "P1: STC (8.0+0.08s)" [2754, 2816, 2881, 2961, 3009]
  line "P1: LTC (60.0+0.60s)" [3123, 3186, 3229, 3241, 3294]
  line "P1: VLTC (2m24s+1.12s)" [3235, 3243, 3293, 3306, 3363]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.14 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3363 | 42 | 144 | 53% | 3341 | 68% |
|  |  | E1 | 3370 | 44 | 144 | 52% | 3355 | 54% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3294 | 43 | 144 | 48% | 3309 | 63% |
|  |  | E1 | 3285 | 32 | 256 | 52% | 3270 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3009 | 40 | 172 | 49% | 3019 | 52% |
|  |  | E1 | 3013 | 35 | 242 | 50% | 3017 | 46% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.12 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3306 | 42 | 148 | 46% | 3335 | 63% |
|  |  | E1 | 3329 | 43 | 144 | 52% | 3313 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3241 | 100 | 24 | 52% | 3227 | 71% |
|  |  | E1 | 3243 | 40 | 168 | 49% | 3248 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2961 | 44 | 148 | 47% | 2984 | 47% |
|  |  | E1 | 2923 | 38 | 216 | 53% | 2897 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.7 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3293 | 38 | 190 | 51% | 3283 | 58% |
|  |  | E1 | 3260 | 32 | 268 | 49% | 3272 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3229 | 46 | 128 | 51% | 3220 | 54% |
|  |  | E1 | 3146 | 39 | 192 | 49% | 3152 | 47% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2881 | 39 | 188 | 53% | 2854 | 47% |
|  |  | E1 | 2804 | 32 | 298 | 47% | 2826 | 41% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3243 | 34 | 240 | 51% | 3220 | 57% |
|  |  | E1 | 3270 | 32 | 270 | 51% | 3254 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3186 | 34 | 252 | 52% | 3137 | 53% |
|  |  | E1 | 3155 | 29 | 358 | 56% | 3082 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2816 | 37 | 232 | 52% | 2768 | 39% |
|  |  | E1 | 2822 | 30 | 384 | 57% | 2720 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3191 | 32 | 272 | 48% | 3202 | 57% |
|  |  | P1 | 3235 | 41 | 164 | 54% | 3208 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3170 | 39 | 188 | 50% | 3166 | 51% |
|  |  | P1 | 3123 | 44 | 140 | 50% | 3127 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2754 | 43 | 164 | 50% | 2755 | 39% |
|  |  | E1 | 2759 | 33 | 290 | 46% | 2795 | 37% |