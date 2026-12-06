# Engine: Cadence

Author: Michael Grounds

Home: https://github.com/grounzero/cadence

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-25 | 2921<sub>(+729) | 3148<sub>(+553) | 3286<sub>(+622) |  |
| 0.6.0 | 2026-11-14 | 2192 | 2595 | 2664 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-25 | 2951<sub>(+722) | 3194<sub>(+548) | 3287<sub>(+619) |  |
| 0.6.0 | 2026-11-14 | 2229 | 2646 | 2668 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-14 | 2229 | 2646 | 2668 |  |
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

Generated: 2026-12-06 05:37:15

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.6.0", "0.7.0"]
  y-axis "Elo Rating" 2100 --> 3300
  line "E1: STC (8.0+0.08s)" [2192, 2921]
  line "E1: LTC (60.0+0.60s)" [2595, 3148]
  line "E1: VLTC (2m24s+1.12s)" [2664, 3286]
  line "P1: STC (8.0+0.08s)" [2229, 2951]
  line "P1: LTC (60.0+0.60s)" [2646, 3194]
  line "P1: VLTC (2m24s+1.12s)" [2668, 3287]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3287 | 37 | 200 | 50% | 3276 | 61% |
|  |  | E1 | 3286 | 28 | 342 | 50% | 3274 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3194 | 34 | 248 | 56% | 3135 | 57% |
|  |  | E1 | 3148 | 31 | 304 | 56% | 3093 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2951 | 38 | 208 | 56% | 2874 | 50% |
|  |  | E1 | 2921 | 32 | 304 | 56% | 2847 | 46% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2668 | 43 | 188 | 57% | 2595 | 26% |
|  |  | E1 | 2664 | 37 | 240 | 55% | 2619 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2595 | 39 | 224 | 50% | 2593 | 25% |
|  |  | P1 | 2646 | 41 | 208 | 53% | 2612 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2192 | 41 | 206 | 50% | 2198 | 27% |
|  |  | P1 | 2229 | 43 | 192 | 47% | 2268 | 21% |