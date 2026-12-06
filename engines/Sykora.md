# Engine: Sykora

Author: Sullivan Bognar

Home: https://github.com/sb2bg/sykora

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-23 | 3070<sub>(+269) | 3414<sub>(+233) | 3487<sub>(+186) |  |
| 4.0 | 2026-08-02 | 2801<sub>(+347) | 3181<sub>(+207) | 3301<sub>(+164) |  |
| 3.1 | 2026-07-15 | 2454 | 2974 | 3137 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-23 | 3193<sub>(+300) | 3405<sub>(+81) | 3498<sub>(+177) |  |
| 4.0 | 2026-08-02 | 2893<sub>(+499) | 3324<sub>(+309) | 3321<sub>(+134) |  |
| 3.1 | 2026-07-15 | 2394 | 3015 | 3187 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.0 | 2026-08-02 | 2955<sub>(+235) | 3287<sub>(+177) | 3376<sub>(+182) |  |
| 3.1 | 2026-07-15 | 2720<sub>(+374) | 3110<sub>(+98) | 3194<sub>(+131) |  |
| 3.0 | 2026-07-12 | 2346<sub>(+337) | 3012<sub>(+645) | 3063<sub>(+613) |  |
| 0.2.1 | 2026-03-02 | 2009<sub>(+115) | 2367<sub>(+134) | 2450<sub>(+24) |  |
| 0.1.0 | 2026-02-17 | 1894 | 2233 | 2426 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Sykora+<version>&body=###%20Engine%20name%0ASykora%0A%0A###%20Version%0A4.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 10:03:30

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.1", "4.0", "4.2"]
  y-axis "Elo Rating" 2300 --> 3500
  line "E1: STC (8.0+0.08s)" [2454, 2801, 3070]
  line "E1: LTC (60.0+0.60s)" [2974, 3181, 3414]
  line "E1: VLTC (2m24s+1.12s)" [3137, 3301, 3487]
  line "P1: STC (8.0+0.08s)" [2394, 2893, 3193]
  line "P1: LTC (60.0+0.60s)" [3015, 3324, 3405]
  line "P1: VLTC (2m24s+1.12s)" [3187, 3321, 3498]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.1.0", "0.2.1", "3.0", "3.1", "4.0"]
  y-axis "Elo Rating" 1800 --> 3400
  line "T1: STC (8.0+0.08s)" [1894, 2009, 2346, 2720, 2955]
  line "T1: LTC (60.0+0.60s)" [2233, 2367, 3012, 3110, 3287]
  line "T1: VLTC (2m24s+1.12s)" [2426, 2450, 3063, 3194, 3376]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3498 | 71 | 46 | 54% | 3461 | 83% |
|  |  | E1 | 3487 | 70 | 48 | 51% | 3474 | 81% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3405 | 57 | 78 | 54% | 3371 | 68% |
|  |  | E1 | 3414 | 32 | 248 | 57% | 3356 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3193 | 61 | 68 | 58% | 3129 | 72% |
|  |  | E1 | 3070 | 35 | 212 | 58% | 3008 | 65% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3376 | 30 | 262 | 48% | 3386 | 78% |
|  |  | P1 | 3321 | 34 | 228 | 56% | 3235 | 67% |
|  |  | E1 | 3301 | 32 | 260 | 56% | 3179 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3287 | 33 | 224 | 54% | 3260 | 76% |
|  |  | P1 | 3324 | 46 | 118 | 53% | 3286 | 74% |
|  |  | E1 | 3181 | 25 | 432 | 58% | 3067 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2955 | 33 | 236 | 55% | 2916 | 72% |
|  |  | P1 | 2893 | 33 | 236 | 59% | 2826 | 71% |
|  |  | E1 | 2801 | 28 | 332 | 57% | 2718 | 69% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3187 | 97 | 28 | 43% | 3237 | 64% |
|  |  | E1 | 3137 | 79 | 48 | 45% | 3198 | 52% |
|  |  | T1 | 3194 | 44 | 132 | 50% | 3191 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3015 | 102 | 34 | 49% | 2893 | 50% |
|  |  | E1 | 2974 | 68 | 72 | 65% | 2758 | 49% |
|  |  | T1 | 3110 | 44 | 132 | 52% | 3101 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2454 | 59 | 76 | 52% | 2423 | 67% |
|  |  | T1 | 2720 | 46 | 126 | 51% | 2707 | 63% |
|  |  | P1 | 2394 | 84 | 44 | 73% | 2191 | 55% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3063 | 48 | 124 | 56% | 2998 | 57% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3012 | 56 | 96 | 54% | 2965 | 46% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2346 | 34 | 240 | 65% | 2236 | 62% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2450 | 36 | 254 | 53% | 2426 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2367 | 33 | 304 | 50% | 2363 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2009 | 34 | 306 | 51% | 1998 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2426 | 126 | 28 | 21% | 2730 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2233 | 70 | 70 | 46% | 2265 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1894 | 97 | 40 | 41% | 2016 | 23% |