# Engine: Arabica

Author: Genio Mo

Home: https://github.com/geniomdev/arabica-chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4.14 | 2026-11-27 | 3016<sub>(+93) | 3281<sub>(+37) | 3364<sub>(+35) |  |
| 0.4.12 | 2026-11-26 | 2923<sub>(+119) | 3244<sub>(+100) | 3329<sub>(+69) |  |
| 0.4.7 | 2026-11-11 | 2804<sub>(-18) | 3144<sub>(-11) | 3260<sub>(-10) |  |
| 0.4.1 | 2026-11-01 | 2822<sub>(+63) | 3155<sub>(-13) | 3270<sub>(+80) |  |
| 0.3.2 | 2026-10-27 | 2759 | 3168 | 3190 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4.14 | 2026-11-27 | 3024<sub>(+62) | 3289<sub>(+48) | 3363<sub>(+54) |  |
| 0.4.12 | 2026-11-26 | 2962<sub>(+80) | 3241<sub>(+10) | 3309<sub>(+15) |  |
| 0.4.7 | 2026-11-11 | 2882<sub>(+63) | 3231<sub>(+44) | 3294<sub>(+50) |  |
| 0.4.1 | 2026-11-01 | 2819<sub>(+64) | 3187<sub>(+64) | 3244<sub>(+8) |  |
| 0.3.2 | 2026-10-27 | 2755 | 3123 | 3236 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.3.2 | 2026-10-27 | 2755 | 3123 | 3236 |  |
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

Generated: 2026-11-29 05:35:50

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.3.2", "0.4.1", "0.4.7", "0.4.12", "0.4.14"]
  y-axis "Elo Rating" 2700 --> 3400
  line "E1: STC (8.0+0.08s)" [2759, 2822, 2804, 2923, 3016]
  line "E1: LTC (60.0+0.60s)" [3168, 3155, 3144, 3244, 3281]
  line "E1: VLTC (2m24s+1.12s)" [3190, 3270, 3260, 3329, 3364]
  line "P1: STC (8.0+0.08s)" [2755, 2819, 2882, 2962, 3024]
  line "P1: LTC (60.0+0.60s)" [3123, 3187, 3231, 3241, 3289]
  line "P1: VLTC (2m24s+1.12s)" [3236, 3244, 3294, 3309, 3363]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.14 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3363 | 50 | 100 | 54% | 3335 | 67% |
|  |  | E1 | 3364 | 47 | 124 | 52% | 3353 | 53% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3289 | 47 | 116 | 47% | 3313 | 63% |
|  |  | E1 | 3281 | 36 | 208 | 52% | 3266 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3024 | 43 | 148 | 51% | 3019 | 53% |
|  |  | E1 | 3016 | 37 | 218 | 50% | 3019 | 46% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.12 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3309 | 43 | 144 | 46% | 3337 | 62% |
|  |  | E1 | 3329 | 45 | 136 | 52% | 3313 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3241 | 100 | 24 | 52% | 3228 | 71% |
|  |  | E1 | 3244 | 42 | 152 | 49% | 3249 | 61% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2962 | 45 | 144 | 47% | 2985 | 47% |
|  |  | E1 | 2923 | 41 | 188 | 54% | 2892 | 37% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.7 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3294 | 38 | 190 | 51% | 3285 | 58% |
|  |  | E1 | 3260 | 32 | 268 | 49% | 3271 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3231 | 46 | 128 | 51% | 3221 | 54% |
|  |  | E1 | 3144 | 39 | 192 | 49% | 3151 | 47% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2882 | 39 | 188 | 53% | 2855 | 47% |
|  |  | E1 | 2804 | 32 | 298 | 47% | 2826 | 41% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3244 | 34 | 240 | 51% | 3221 | 57% |
|  |  | E1 | 3270 | 32 | 270 | 51% | 3252 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3187 | 34 | 252 | 52% | 3139 | 53% |
|  |  | E1 | 3155 | 29 | 358 | 56% | 3082 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2819 | 37 | 232 | 52% | 2770 | 39% |
|  |  | E1 | 2822 | 30 | 384 | 57% | 2720 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3236 | 41 | 164 | 54% | 3209 | 57% |
|  |  | E1 | 3190 | 32 | 272 | 48% | 3202 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3123 | 44 | 140 | 50% | 3125 | 55% |
|  |  | E1 | 3168 | 39 | 188 | 50% | 3166 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2755 | 43 | 164 | 50% | 2757 | 39% |
|  |  | E1 | 2759 | 33 | 290 | 46% | 2795 | 37% |