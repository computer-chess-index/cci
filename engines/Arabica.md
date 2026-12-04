# Engine: Arabica

Author: Genio Mo

Home: https://github.com/geniomdev/arabica-chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4.14 | 2026-11-27 | 3013<sub>(+93) | 3276<sub>(+45) | 3366<sub>(+41) |  |
| 0.4.12 | 2026-11-26 | 2920<sub>(+119) | 3231<sub>(+90) | 3325<sub>(+69) |  |
| 0.4.7 | 2026-11-11 | 2801<sub>(-18) | 3141<sub>(-10) | 3256<sub>(-11) |  |
| 0.4.1 | 2026-11-01 | 2819<sub>(+62) | 3151<sub>(-15) | 3267<sub>(+80) |  |
| 0.3.2 | 2026-10-27 | 2757 | 3166 | 3187 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4.14 | 2026-11-27 | 3019<sub>(+65) | 3291<sub>(+48) | 3364<sub>(+56) |  |
| 0.4.12 | 2026-11-26 | 2954<sub>(+72) | 3243<sub>(+12) | 3308<sub>(+14) |  |
| 0.4.7 | 2026-11-11 | 2882<sub>(+63) | 3231<sub>(+44) | 3294<sub>(+50) |  |
| 0.4.1 | 2026-11-01 | 2819<sub>(+61) | 3187<sub>(+62) | 3244<sub>(+8) |  |
| 0.3.2 | 2026-10-27 | 2758 | 3125 | 3236 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.3.2 | 2026-10-27 | 2758 | 3125 | 3236 |  |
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

Generated: 2026-12-04 05:35:50

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.3.2", "0.4.1", "0.4.7", "0.4.12", "0.4.14"]
  y-axis "Elo Rating" 2700 --> 3400
  line "E1: STC (8.0+0.08s)" [2757, 2819, 2801, 2920, 3013]
  line "E1: LTC (60.0+0.60s)" [3166, 3151, 3141, 3231, 3276]
  line "E1: VLTC (2m24s+1.12s)" [3187, 3267, 3256, 3325, 3366]
  line "P1: STC (8.0+0.08s)" [2758, 2819, 2882, 2954, 3019]
  line "P1: LTC (60.0+0.60s)" [3125, 3187, 3231, 3243, 3291]
  line "P1: VLTC (2m24s+1.12s)" [3236, 3244, 3294, 3308, 3364]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.14 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3366 | 44 | 144 | 52% | 3351 | 54% |
|  |  | P1 | 3364 | 41 | 148 | 53% | 3343 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3276 | 31 | 280 | 51% | 3270 | 61% |
|  |  | P1 | 3291 | 39 | 172 | 48% | 3308 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3013 | 34 | 262 | 50% | 3013 | 44% |
|  |  | P1 | 3019 | 38 | 194 | 50% | 3021 | 51% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.12 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3308 | 42 | 148 | 46% | 3336 | 63% |
|  |  | E1 | 3325 | 41 | 160 | 52% | 3312 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3243 | 100 | 24 | 52% | 3229 | 71% |
|  |  | E1 | 3231 | 39 | 180 | 48% | 3243 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2954 | 43 | 156 | 46% | 2985 | 47% |
|  |  | E1 | 2920 | 38 | 216 | 53% | 2894 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.7 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3256 | 32 | 268 | 49% | 3268 | 57% |
|  |  | P1 | 3294 | 38 | 190 | 51% | 3285 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3141 | 39 | 192 | 49% | 3147 | 47% |
|  |  | P1 | 3231 | 46 | 128 | 51% | 3222 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2801 | 32 | 298 | 47% | 2823 | 41% |
|  |  | P1 | 2882 | 39 | 188 | 53% | 2855 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3244 | 34 | 240 | 51% | 3221 | 57% |
|  |  | E1 | 3267 | 32 | 270 | 51% | 3249 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3187 | 34 | 252 | 52% | 3139 | 53% |
|  |  | E1 | 3151 | 29 | 358 | 56% | 3078 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2819 | 37 | 232 | 52% | 2772 | 39% |
|  |  | E1 | 2819 | 30 | 384 | 57% | 2718 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3236 | 41 | 164 | 54% | 3209 | 57% |
|  |  | E1 | 3187 | 32 | 272 | 48% | 3200 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3125 | 44 | 140 | 50% | 3128 | 55% |
|  |  | E1 | 3166 | 39 | 188 | 50% | 3162 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2757 | 33 | 290 | 46% | 2792 | 37% |
|  |  | P1 | 2758 | 43 | 164 | 50% | 2759 | 39% |