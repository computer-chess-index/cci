# Engine: Sykora

Author: Sullivan Bognar

Home: https://github.com/sb2bg/sykora

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-23 | 3119<sub>(+275) | 3461<sub>(+233) | 3540<sub>(+191) |  |
| 4.0 | 2026-08-02 | 2844<sub>(+342) | 3228<sub>(+208) | 3349<sub>(+164) |  |
| 3.1 | 2026-07-15 | 2502 | 3020 | 3185 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2 | 2026-11-23 | 3191<sub>(+298) | 3417<sub>(+91) | 3499<sub>(+177) |  |
| 4.0 | 2026-08-02 | 2893<sub>(+497) | 3326<sub>(+311) | 3322<sub>(+133) |  |
| 3.1 | 2026-07-15 | 2396 | 3015 | 3189 |  |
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

Generated: 2026-12-04 05:44:20

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["3.1", "4.0", "4.2"]
  y-axis "Elo Rating" 2300 --> 3600
  line "E1: STC (8.0+0.08s)" [2502, 2844, 3119]
  line "E1: LTC (60.0+0.60s)" [3020, 3228, 3461]
  line "E1: VLTC (2m24s+1.12s)" [3185, 3349, 3540]
  line "P1: STC (8.0+0.08s)" [2396, 2893, 3191]
  line "P1: LTC (60.0+0.60s)" [3015, 3326, 3417]
  line "P1: VLTC (2m24s+1.12s)" [3189, 3322, 3499]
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
| 4.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3499 | 75 | 42 | 55% | 3461 | 81% |
|  |  | E1 | 3540 | 80 | 36 | 51% | 3522 | 81% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3417 | 66 | 58 | 57% | 3366 | 66% |
|  |  | E1 | 3461 | 33 | 240 | 58% | 3402 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3191 | 69 | 52 | 60% | 3114 | 73% |
|  |  | E1 | 3119 | 38 | 188 | 59% | 3046 | 65% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3322 | 34 | 220 | 56% | 3235 | 67% |
|  |  | E1 | 3349 | 33 | 248 | 56% | 3220 | 65% |
|  |  | T1 | 3376 | 30 | 262 | 48% | 3386 | 78% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3228 | 25 | 428 | 58% | 3114 | 64% |
|  |  | T1 | 3287 | 33 | 224 | 54% | 3260 | 76% |
|  |  | P1 | 3326 | 46 | 118 | 53% | 3290 | 74% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2844 | 28 | 328 | 57% | 2758 | 69% |
|  |  | T1 | 2955 | 33 | 236 | 55% | 2916 | 72% |
|  |  | P1 | 2893 | 33 | 232 | 58% | 2827 | 71% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3194 | 44 | 132 | 50% | 3191 | 70% |
|  |  | P1 | 3189 | 97 | 28 | 43% | 3239 | 64% |
|  |  | E1 | 3185 | 79 | 48 | 45% | 3247 | 52% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3110 | 44 | 132 | 52% | 3101 | 64% |
|  |  | P1 | 3015 | 102 | 34 | 49% | 2894 | 50% |
|  |  | E1 | 3020 | 68 | 72 | 65% | 2804 | 49% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2720 | 46 | 126 | 51% | 2707 | 63% |
|  |  | P1 | 2396 | 84 | 44 | 73% | 2194 | 55% |
|  |  | E1 | 2502 | 59 | 76 | 52% | 2472 | 67% |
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