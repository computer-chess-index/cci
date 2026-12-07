# Engine: LittleWing

Author: Vincent Ollivier

Home: https://github.com/vinc/littlewing

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.8.1 | 2026-10-17 | 1941<sub>(+6) | 2261<sub>(-19) | 2365<sub>(+36) |  |
| 0.8.0 | 2026-03-03 | 1935 | 2280 | 2329 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.8.1 | 2026-10-17 | 2009<sub>(-4) | 2313<sub>(+37) | 2349<sub>(-18) |  |
| 0.8.0 | 2026-03-03 | 2013 | 2276 | 2367 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.8.0 | 2026-03-03 | 2074 | 2344 | 2407 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+LittleWing+<version>&body=###%20Engine%20name%0ALittleWing%0A%0A###%20Version%0A0.8.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 06:42:22

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.8.0", "0.8.1"]
  y-axis "Elo Rating" 1900 --> 2400
  line "E1: STC (8.0+0.08s)" [1935, 1941]
  line "E1: LTC (60.0+0.60s)" [2280, 2261]
  line "E1: VLTC (2m24s+1.12s)" [2329, 2365]
  line "P1: STC (8.0+0.08s)" [2013, 2009]
  line "P1: LTC (60.0+0.60s)" [2276, 2313]
  line "P1: VLTC (2m24s+1.12s)" [2367, 2349]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.8.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2349 | 44 | 194 | 47% | 2392 | 20% |
|  |  | E1 | 2365 | 33 | 324 | 52% | 2325 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2313 | 43 | 186 | 48% | 2329 | 23% |
|  |  | E1 | 2261 | 33 | 324 | 50% | 2245 | 20% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2009 | 39 | 244 | 49% | 2018 | 20% |
|  |  | E1 | 1941 | 34 | 332 | 50% | 1935 | 16% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2329 | 38 | 252 | 50% | 2327 | 24% |
|  |  | T1 | 2407 | 26 | 516 | 51% | 2398 | 22% |
|  |  | P1 | 2367 | 41 | 204 | 47% | 2372 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2280 | 38 | 252 | 50% | 2284 | 19% |
|  |  | T1 | 2344 | 26 | 524 | 53% | 2313 | 23% |
|  |  | P1 | 2276 | 38 | 232 | 48% | 2295 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2074 | 24 | 644 | 52% | 2052 | 20% |
|  |  | P1 | 2013 | 40 | 240 | 50% | 2030 | 18% |
|  |  | E1 | 1935 | 34 | 324 | 46% | 1994 | 19% |