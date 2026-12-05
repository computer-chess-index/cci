# Engine: Crustik

Author: Dejon Eltahan

Home: https://github.com/Dejon51/Crustik

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.5.0 | 2026-11-16 | 3009<sub>(+433) | 3274<sub>(+394) | 3335<sub>(+380) |  |
| 0.3.0 | 2026-08-27 | 2576 | 2880 | 2955 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.5.0 | 2026-11-16 | 3081<sub>(+467) | 3302<sub>(+386) | 3353<sub>(+378) |  |
| 0.3.0 | 2026-08-27 | 2614 | 2916 | 2975 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.3.0 | 2026-08-27 | 2655 | 2928 | 3004 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Crustik+<version>&body=###%20Engine%20name%0ACrustik%0A%0A###%20Version%0A0.3.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-05 08:14:30

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.3.0", "0.5.0"]
  y-axis "Elo Rating" 2500 --> 3400
  line "E1: STC (8.0+0.08s)" [2576, 3009]
  line "E1: LTC (60.0+0.60s)" [2880, 3274]
  line "E1: VLTC (2m24s+1.12s)" [2955, 3335]
  line "P1: STC (8.0+0.08s)" [2614, 3081]
  line "P1: LTC (60.0+0.60s)" [2916, 3302]
  line "P1: VLTC (2m24s+1.12s)" [2975, 3353]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3353 | 36 | 204 | 52% | 3336 | 65% |
|  |  | E1 | 3335 | 30 | 284 | 53% | 3312 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3302 | 35 | 214 | 51% | 3290 | 60% |
|  |  | E1 | 3274 | 28 | 332 | 51% | 3266 | 65% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3081 | 37 | 200 | 52% | 3065 | 54% |
|  |  | E1 | 3009 | 31 | 296 | 52% | 2993 | 49% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2975 | 35 | 246 | 51% | 2965 | 46% |
|  |  | E1 | 2955 | 26 | 440 | 49% | 2962 | 46% |
|  |  | T1 | 3004 | 33 | 282 | 51% | 3000 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2916 | 34 | 258 | 50% | 2915 | 41% |
|  |  | E1 | 2880 | 27 | 426 | 49% | 2889 | 41% |
|  |  | T1 | 2928 | 33 | 270 | 51% | 2916 | 46% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2576 | 29 | 382 | 48% | 2592 | 34% |
|  |  | T1 | 2655 | 34 | 272 | 50% | 2651 | 38% |
|  |  | P1 | 2614 | 31 | 330 | 51% | 2610 | 39% |