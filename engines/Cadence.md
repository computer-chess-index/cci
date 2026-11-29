# Engine: Cadence

Author: Michael Grounds

Home: https://github.com/grounzero/cadence

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-25 | 2967<sub>(+726) | 3185<sub>(+539) | 3353<sub>(+680) |  |
| 0.6.0 | 2026-11-14 | 2241 | 2646 | 2673 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-25 | 2951<sub>(+726) | 3200<sub>(+542) | 3310<sub>(+641) |  |
| 0.6.0 | 2026-11-14 | 2225 | 2658 | 2669 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-14 | 2225 | 2658 | 2669 |  |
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

Generated: 2026-11-29 05:36:43

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.6.0", "0.7.0"]
  y-axis "Elo Rating" 2200 --> 3400
  line "E1: STC (8.0+0.08s)" [2241, 2967]
  line "E1: LTC (60.0+0.60s)" [2646, 3185]
  line "E1: VLTC (2m24s+1.12s)" [2673, 3353]
  line "P1: STC (8.0+0.08s)" [2225, 2951]
  line "P1: LTC (60.0+0.60s)" [2658, 3200]
  line "P1: VLTC (2m24s+1.12s)" [2669, 3310]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3310 | 50 | 108 | 53% | 3267 | 61% |
|  |  | E1 | 3353 | 37 | 194 | 53% | 3314 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3200 | 38 | 196 | 58% | 3121 | 54% |
|  |  | E1 | 3185 | 39 | 192 | 57% | 3113 | 51% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2951 | 46 | 144 | 58% | 2844 | 51% |
|  |  | E1 | 2967 | 33 | 276 | 57% | 2888 | 46% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2669 | 43 | 188 | 57% | 2597 | 26% |
|  |  | E1 | 2673 | 46 | 160 | 52% | 2657 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2658 | 42 | 192 | 54% | 2611 | 28% |
|  |  | E1 | 2646 | 39 | 224 | 50% | 2645 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2225 | 45 | 180 | 46% | 2275 | 21% |
|  |  | E1 | 2241 | 41 | 206 | 50% | 2246 | 27% |