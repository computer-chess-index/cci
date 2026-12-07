# Engine: Sapling

Author: Timothy Jones

Home: https://github.com/Timmoth/Sapling

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.1.0 | 2026-10-31 | 3015<sub>(+21) | 3266<sub>(0) | 3355<sub>(+15) |  |
| 2.0.0 | 2026-10-21 | 2994 | 3266 | 3340 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.1.0 | 2026-10-31 | 3079<sub>(+44) | 3303<sub>(-14) | 3380<sub>(+20) |  |
| 2.0.0 | 2026-10-21 | 3035 | 3317 | 3360 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0.0 | 2026-10-21 | 3035 | 3317 | 3360 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Sapling+<version>&body=###%20Engine%20name%0ASapling%0A%0A###%20Version%0A2.1.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 07:16:21

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.0.0", "2.1.0"]
  y-axis "Elo Rating" 2900 --> 3400
  line "E1: STC (8.0+0.08s)" [2994, 3015]
  line "E1: LTC (60.0+0.60s)" [3266, 3266]
  line "E1: VLTC (2m24s+1.12s)" [3340, 3355]
  line "P1: STC (8.0+0.08s)" [3035, 3079]
  line "P1: LTC (60.0+0.60s)" [3317, 3303]
  line "P1: VLTC (2m24s+1.12s)" [3360, 3380]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3380 | 37 | 176 | 49% | 3384 | 75% |
|  |  | E1 | 3355 | 26 | 356 | 50% | 3355 | 73% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3303 | 26 | 376 | 52% | 3287 | 64% |
|  |  | E1 | 3266 | 25 | 430 | 49% | 3271 | 66% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3079 | 33 | 254 | 50% | 3079 | 58% |
|  |  | E1 | 3015 | 29 | 356 | 51% | 3008 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3340 | 29 | 380 | 61% | 2992 | 54% |
|  |  | P1 | 3360 | 38 | 258 | 67% | 2732 | 48% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3266 | 26 | 464 | 60% | 2990 | 54% |
|  |  | P1 | 3317 | 37 | 258 | 67% | 2726 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2994 | 30 | 360 | 56% | 2758 | 43% |
|  |  | P1 | 3035 | 37 | 268 | 65% | 2550 | 41% |