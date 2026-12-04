# Engine: Cadence

Author: Michael Grounds

Home: https://github.com/grounzero/cadence

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-25 | 2969<sub>(+729) | 3194<sub>(+551) | 3335<sub>(+634) |  |
| 0.6.0 | 2026-11-14 | 2240 | 2643 | 2701 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-25 | 2948<sub>(+723) | 3200<sub>(+542) | 3301<sub>(+631) |  |
| 0.6.0 | 2026-11-14 | 2225 | 2658 | 2670 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-14 | 2225 | 2658 | 2670 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Cadence+<version>&body=###%20Engine%20name%0ACadence%0A%0A###%20Version%0A0.7.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-04 05:36:46

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.6.0", "0.7.0"]
  y-axis "Elo Rating" 2200 --> 3400
  line "E1: STC (8.0+0.08s)" [2240, 2969]
  line "E1: LTC (60.0+0.60s)" [2643, 3194]
  line "E1: VLTC (2m24s+1.12s)" [2701, 3335]
  line "P1: STC (8.0+0.08s)" [2225, 2948]
  line "P1: LTC (60.0+0.60s)" [2658, 3200]
  line "P1: VLTC (2m24s+1.12s)" [2670, 3301]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3301 | 44 | 136 | 51% | 3272 | 63% |
|  |  | E1 | 3335 | 28 | 334 | 50% | 3321 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3200 | 34 | 240 | 56% | 3136 | 56% |
|  |  | E1 | 3194 | 32 | 280 | 56% | 3137 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2969 | 32 | 300 | 56% | 2893 | 46% |
|  |  | P1 | 2948 | 38 | 204 | 56% | 2876 | 50% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2670 | 43 | 188 | 57% | 2599 | 26% |
|  |  | E1 | 2701 | 41 | 200 | 54% | 2660 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2658 | 41 | 200 | 54% | 2614 | 27% |
|  |  | E1 | 2643 | 39 | 224 | 50% | 2642 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2225 | 44 | 184 | 46% | 2275 | 21% |
|  |  | E1 | 2240 | 41 | 206 | 50% | 2245 | 27% |