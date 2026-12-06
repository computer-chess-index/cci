# Engine: Arabica

Author: Genio Mo

Home: https://github.com/geniomdev/arabica-chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4.14 | 2026-11-27 | 2965<sub>(+91) | 3225<sub>(+51) | 3318<sub>(+40) |  |
| 0.4.12 | 2026-11-26 | 2874<sub>(+120) | 3174<sub>(+80) | 3278<sub>(+70) |  |
| 0.4.7 | 2026-11-11 | 2754<sub>(-18) | 3094<sub>(-10) | 3208<sub>(-10) |  |
| 0.4.1 | 2026-11-01 | 2772<sub>(+61) | 3104<sub>(-15) | 3218<sub>(+79) |  |
| 0.3.2 | 2026-10-27 | 2711 | 3119 | 3139 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.4.14 | 2026-11-27 | 3020<sub>(+76) | 3294<sub>(+54) | 3355<sub>(+50) |  |
| 0.4.12 | 2026-11-26 | 2944<sub>(+64) | 3240<sub>(+12) | 3305<sub>(+14) |  |
| 0.4.7 | 2026-11-11 | 2880<sub>(+64) | 3228<sub>(+43) | 3291<sub>(+50) |  |
| 0.4.1 | 2026-11-01 | 2816<sub>(+61) | 3185<sub>(+62) | 3241<sub>(+6) |  |
| 0.3.2 | 2026-10-27 | 2755 | 3123 | 3235 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.3.2 | 2026-10-27 | 2755 | 3123 | 3235 |  |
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

Generated: 2026-12-06 08:14:27

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.3.2", "0.4.1", "0.4.7", "0.4.12", "0.4.14"]
  y-axis "Elo Rating" 2700 --> 3400
  line "E1: STC (8.0+0.08s)" [2711, 2772, 2754, 2874, 2965]
  line "E1: LTC (60.0+0.60s)" [3119, 3104, 3094, 3174, 3225]
  line "E1: VLTC (2m24s+1.12s)" [3139, 3218, 3208, 3278, 3318]
  line "P1: STC (8.0+0.08s)" [2755, 2816, 2880, 2944, 3020]
  line "P1: LTC (60.0+0.60s)" [3123, 3185, 3228, 3240, 3294]
  line "P1: VLTC (2m24s+1.12s)" [3235, 3241, 3291, 3305, 3355]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.14 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3355 | 36 | 192 | 51% | 3344 | 69% |
|  |  | E1 | 3318 | 43 | 148 | 52% | 3303 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3294 | 37 | 184 | 49% | 3303 | 65% |
|  |  | E1 | 3225 | 30 | 296 | 50% | 3222 | 61% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3020 | 37 | 204 | 50% | 3020 | 52% |
|  |  | E1 | 2965 | 33 | 274 | 50% | 2967 | 43% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.12 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3305 | 42 | 148 | 46% | 3333 | 63% |
|  |  | E1 | 3278 | 41 | 164 | 52% | 3263 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3240 | 100 | 24 | 52% | 3225 | 71% |
|  |  | E1 | 3174 | 34 | 232 | 48% | 3191 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2944 | 41 | 172 | 46% | 2979 | 47% |
|  |  | E1 | 2874 | 38 | 220 | 53% | 2849 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.7 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3291 | 38 | 190 | 51% | 3282 | 58% |
|  |  | E1 | 3208 | 32 | 268 | 49% | 3220 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3228 | 46 | 128 | 51% | 3220 | 54% |
|  |  | E1 | 3094 | 39 | 192 | 49% | 3100 | 47% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2880 | 39 | 188 | 53% | 2853 | 47% |
|  |  | E1 | 2754 | 32 | 298 | 47% | 2777 | 41% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3241 | 34 | 240 | 51% | 3220 | 57% |
|  |  | E1 | 3218 | 32 | 270 | 51% | 3201 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3185 | 34 | 252 | 52% | 3136 | 53% |
|  |  | E1 | 3104 | 29 | 358 | 56% | 3032 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2816 | 37 | 232 | 52% | 2769 | 39% |
|  |  | E1 | 2772 | 30 | 384 | 57% | 2670 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3235 | 41 | 164 | 54% | 3206 | 57% |
|  |  | E1 | 3139 | 32 | 272 | 48% | 3151 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3123 | 44 | 140 | 50% | 3125 | 55% |
|  |  | E1 | 3119 | 39 | 188 | 50% | 3116 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2755 | 43 | 164 | 50% | 2757 | 39% |
|  |  | E1 | 2711 | 33 | 290 | 46% | 2745 | 37% |