# Engine: Crustik

Author: Dejon Eltahan

Home: https://github.com/Dejon51/Crustik

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.5.0 | 2026-11-16 | 3058<sub>(+434) | 3318<sub>(+388) | 3378<sub>(+374) |  |
| 0.3.0 | 2026-08-27 | 2624 | 2930 | 3004 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.5.0 | 2026-11-16 | 3073<sub>(+466) | 3291<sub>(+384) | 3351<sub>(+386) |  |
| 0.3.0 | 2026-08-27 | 2607 | 2907 | 2965 |  |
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

Generated: 2026-12-02 05:37:50

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.3.0", "0.5.0"]
  y-axis "Elo Rating" 2600 --> 3400
  line "E1: STC (8.0+0.08s)" [2624, 3058]
  line "E1: LTC (60.0+0.60s)" [2930, 3318]
  line "E1: VLTC (2m24s+1.12s)" [3004, 3378]
  line "P1: STC (8.0+0.08s)" [2607, 3073]
  line "P1: LTC (60.0+0.60s)" [2907, 3291]
  line "P1: VLTC (2m24s+1.12s)" [2965, 3351]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3351 | 36 | 200 | 52% | 3332 | 66% |
|  |  | E1 | 3378 | 32 | 252 | 53% | 3357 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3291 | 39 | 178 | 51% | 3283 | 61% |
|  |  | E1 | 3318 | 30 | 292 | 51% | 3314 | 64% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3073 | 38 | 192 | 51% | 3060 | 54% |
|  |  | E1 | 3058 | 32 | 280 | 52% | 3042 | 48% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3004 | 33 | 282 | 51% | 3000 | 43% |
|  |  | P1 | 2965 | 35 | 242 | 50% | 2959 | 46% |
|  |  | E1 | 3004 | 26 | 436 | 49% | 3009 | 46% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2928 | 33 | 270 | 51% | 2916 | 46% |
|  |  | P1 | 2907 | 35 | 250 | 50% | 2909 | 41% |
|  |  | E1 | 2930 | 27 | 418 | 49% | 2938 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2607 | 31 | 330 | 51% | 2603 | 39% |
|  |  | E1 | 2624 | 29 | 378 | 48% | 2641 | 35% |
|  |  | T1 | 2655 | 34 | 272 | 50% | 2651 | 38% |