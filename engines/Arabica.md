# Engine: Arabica

Author: Genio Mo

Home: https://github.com/geniomdev/arabica-chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4.14 | 2026-11-27 | 3016<sub>(+86) | 3281<sub>(+40) | 3364<sub>(+35) |  |
| 0.4.12 | 2026-11-26 | 2930<sub>(+126) | 3241<sub>(+95) | 3329<sub>(+69) |  |
| 0.4.7 | 2026-11-11 | 2804<sub>(-18) | 3146<sub>(-9) | 3260<sub>(-10) |  |
| 0.4.1 | 2026-11-01 | 2822<sub>(+63) | 3155<sub>(-15) | 3270<sub>(+79) |  |
| 0.3.2 | 2026-10-27 | 2759 | 3170 | 3191 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4.14 | 2026-11-27 | 3019<sub>(+54) | 3302<sub>(+57) | 3364<sub>(+52) |  |
| 0.4.12 | 2026-11-26 | 2965<sub>(+80) | 3245<sub>(+12) | 3312<sub>(+15) |  |
| 0.4.7 | 2026-11-11 | 2885<sub>(+63) | 3233<sub>(+43) | 3297<sub>(+50) |  |
| 0.4.1 | 2026-11-01 | 2822<sub>(+64) | 3190<sub>(+63) | 3247<sub>(+7) |  |
| 0.3.2 | 2026-10-27 | 2758 | 3127 | 3240 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.3.2 | 2026-10-27 | 2758 | 3127 | 3240 |  |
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

Generated: 2026-11-30 05:35:50

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.3.2", "0.4.1", "0.4.7", "0.4.12", "0.4.14"]
  y-axis "Elo Rating" 2700 --> 3400
  line "E1: STC (8.0+0.08s)" [2759, 2822, 2804, 2930, 3016]
  line "E1: LTC (60.0+0.60s)" [3170, 3155, 3146, 3241, 3281]
  line "E1: VLTC (2m24s+1.12s)" [3191, 3270, 3260, 3329, 3364]
  line "P1: STC (8.0+0.08s)" [2758, 2822, 2885, 2965, 3019]
  line "P1: LTC (60.0+0.60s)" [3127, 3190, 3233, 3245, 3302]
  line "P1: VLTC (2m24s+1.12s)" [3240, 3247, 3297, 3312, 3364]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.14 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3364 | 47 | 124 | 52% | 3353 | 53% |
|  |  | P1 | 3364 | 43 | 136 | 53% | 3344 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3281 | 36 | 208 | 52% | 3266 | 62% |
|  |  | P1 | 3302 | 44 | 136 | 49% | 3314 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3019 | 42 | 156 | 49% | 3023 | 53% |
|  |  | E1 | 3016 | 37 | 218 | 50% | 3020 | 46% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.12 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3312 | 43 | 144 | 46% | 3340 | 62% |
|  |  | E1 | 3329 | 43 | 144 | 52% | 3313 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3245 | 100 | 24 | 52% | 3231 | 71% |
|  |  | E1 | 3241 | 41 | 160 | 49% | 3248 | 61% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2965 | 45 | 144 | 47% | 2988 | 47% |
|  |  | E1 | 2930 | 39 | 200 | 54% | 2894 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.7 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3260 | 32 | 268 | 49% | 3272 | 57% |
|  |  | P1 | 3297 | 38 | 190 | 51% | 3287 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3146 | 39 | 192 | 49% | 3151 | 47% |
|  |  | P1 | 3233 | 46 | 128 | 51% | 3225 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2885 | 39 | 188 | 53% | 2858 | 47% |
|  |  | E1 | 2804 | 32 | 298 | 47% | 2827 | 41% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3247 | 34 | 240 | 51% | 3224 | 57% |
|  |  | E1 | 3270 | 32 | 270 | 51% | 3252 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3190 | 34 | 252 | 52% | 3141 | 53% |
|  |  | E1 | 3155 | 29 | 358 | 56% | 3082 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2822 | 37 | 232 | 52% | 2773 | 39% |
|  |  | E1 | 2822 | 30 | 384 | 57% | 2720 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3240 | 41 | 164 | 54% | 3212 | 57% |
|  |  | E1 | 3191 | 32 | 272 | 48% | 3204 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3170 | 39 | 188 | 50% | 3166 | 51% |
|  |  | P1 | 3127 | 44 | 140 | 50% | 3129 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2759 | 33 | 290 | 46% | 2795 | 37% |
|  |  | P1 | 2758 | 43 | 164 | 50% | 2759 | 39% |