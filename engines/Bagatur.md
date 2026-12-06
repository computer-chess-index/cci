# Engine: Bagatur

Author: Krasimir Topchiyski

Home: https://github.com/bagaturchess/Bagatur

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.5c | 2026-05-30 | 1698<sub>(-44) | 3158<sub>(+25) | 3293<sub>(+31) |  |
| 5.5 | 2026-05-03 | 1742 | 3133 | 3262 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.5c | 2026-05-30 | 2588<sub>(+355) | 3231<sub>(+26) | 3335<sub>(-10) |  |
| 5.5 | 2026-05-03 | 2233 | 3205 | 3345 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.5c | 2026-05-30 | 2938<sub>(-13) | 3249<sub>(-21) | 3317<sub>(-27) |  |
| 5.5 | 2026-05-03 | 2951 | 3270 | 3344 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Bagatur+<version>&body=###%20Engine%20name%0ABagatur%0A%0A###%20Version%0A5.5c" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 08:18:17

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["5.5", "5.5c"]
  y-axis "Elo Rating" 1600 --> 3400
  line "E1: STC (8.0+0.08s)" [1742, 1698]
  line "E1: LTC (60.0+0.60s)" [3133, 3158]
  line "E1: VLTC (2m24s+1.12s)" [3262, 3293]
  line "P1: STC (8.0+0.08s)" [2233, 2588]
  line "P1: LTC (60.0+0.60s)" [3205, 3231]
  line "P1: VLTC (2m24s+1.12s)" [3345, 3335]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["5.5", "5.5c"]
  y-axis "Elo Rating" 2900 --> 3400
  line "T1: STC (8.0+0.08s)" [2951, 2938]
  line "T1: LTC (60.0+0.60s)" [3270, 3249]
  line "T1: VLTC (2m24s+1.12s)" [3344, 3317]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.5c | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3335 | 31 | 306 | 54% | 3204 | 56% |
|  |  | E1 | 3293 | 26 | 420 | 54% | 3198 | 56% |
|  |  | T1 | 3317 | 25 | 414 | 49% | 3325 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3158 | 23 | 610 | 57% | 2959 | 47% |
|  |  | T1 | 3249 | 25 | 416 | 50% | 3248 | 60% |
|  |  | P1 | 3231 | 29 | 360 | 52% | 3150 | 53% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1698 | 26 | 678 | 61% | 1550 | 6% |
|  |  | T1 | 2938 | 25 | 484 | 49% | 2944 | 41% |
|  |  | P1 | 2588 | 32 | 364 | 52% | 2562 | 17% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.5 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3344 | 26 | 402 | 49% | 3353 | 65% |
|  |  | P1 | 3345 | 63 | 80 | 65% | 3102 | 53% |
|  |  | E1 | 3262 | 45 | 132 | 51% | 3254 | 62% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3270 | 25 | 444 | 50% | 3267 | 56% |
|  |  | P1 | 3205 | 52 | 106 | 60% | 3085 | 60% |
|  |  | E1 | 3133 | 41 | 190 | 47% | 3150 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2951 | 28 | 388 | 49% | 2944 | 39% |
|  |  | P1 | 2233 | 68 | 90 | 42% | 2323 | 10% |
|  |  | E1 | 1742 | 46 | 186 | 50% | 1794 | 19% |