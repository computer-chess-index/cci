# Engine: Cadence

Author: Michael Grounds

Home: https://github.com/grounzero/cadence

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-25 | 2923<sub>(+729) | 3150<sub>(+553) | 3286<sub>(+620) |  |
| 0.6.0 | 2026-11-14 | 2194 | 2597 | 2666 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-25 | 2955<sub>(+727) | 3200<sub>(+538) | 3298<sub>(+625) |  |
| 0.6.0 | 2026-11-14 | 2228 | 2662 | 2673 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-14 | 2228 | 2662 | 2673 |  |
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

Generated: 2026-12-05 08:12:43

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.6.0", "0.7.0"]
  y-axis "Elo Rating" 2100 --> 3300
  line "E1: STC (8.0+0.08s)" [2194, 2923]
  line "E1: LTC (60.0+0.60s)" [2597, 3150]
  line "E1: VLTC (2m24s+1.12s)" [2666, 3286]
  line "P1: STC (8.0+0.08s)" [2228, 2955]
  line "P1: LTC (60.0+0.60s)" [2662, 3200]
  line "P1: VLTC (2m24s+1.12s)" [2673, 3298]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3298 | 40 | 172 | 51% | 3281 | 60% |
|  |  | E1 | 3286 | 28 | 338 | 50% | 3275 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3200 | 34 | 248 | 56% | 3140 | 57% |
|  |  | E1 | 3150 | 31 | 300 | 56% | 3094 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2923 | 32 | 304 | 56% | 2849 | 46% |
|  |  | P1 | 2955 | 38 | 208 | 56% | 2880 | 50% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2673 | 43 | 188 | 57% | 2601 | 26% |
|  |  | E1 | 2666 | 38 | 236 | 55% | 2620 | 27% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2662 | 41 | 200 | 54% | 2616 | 27% |
|  |  | E1 | 2597 | 39 | 224 | 50% | 2596 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2228 | 44 | 184 | 46% | 2277 | 21% |
|  |  | E1 | 2194 | 41 | 206 | 50% | 2199 | 27% |