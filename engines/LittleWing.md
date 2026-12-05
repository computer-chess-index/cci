# Engine: LittleWing

Author: Vincent Ollivier

Home: https://github.com/vinc/littlewing

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.8.1 | 2026-10-17 | 1943<sub>(+7) | 2261<sub>(-21) | 2372<sub>(+43) |  |
| 0.8.0 | 2026-03-03 | 1936 | 2282 | 2329 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.8.1 | 2026-10-17 | 2009<sub>(-4) | 2307<sub>(+30) | 2349<sub>(-15) |  |
| 0.8.0 | 2026-03-03 | 2013 | 2277 | 2364 |  |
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

Generated: 2026-12-05 05:40:12

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.8.0", "0.8.1"]
  y-axis "Elo Rating" 1900 --> 2400
  line "E1: STC (8.0+0.08s)" [1936, 1943]
  line "E1: LTC (60.0+0.60s)" [2282, 2261]
  line "E1: VLTC (2m24s+1.12s)" [2329, 2372]
  line "P1: STC (8.0+0.08s)" [2013, 2009]
  line "P1: LTC (60.0+0.60s)" [2277, 2307]
  line "P1: VLTC (2m24s+1.12s)" [2364, 2349]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.8.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2349 | 44 | 186 | 48% | 2391 | 20% |
|  |  | E1 | 2372 | 33 | 316 | 53% | 2323 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2307 | 45 | 174 | 47% | 2330 | 21% |
|  |  | E1 | 2261 | 33 | 324 | 50% | 2246 | 20% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2009 | 39 | 244 | 49% | 2018 | 20% |
|  |  | E1 | 1943 | 34 | 332 | 50% | 1936 | 16% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2329 | 38 | 252 | 50% | 2327 | 24% |
|  |  | T1 | 2407 | 26 | 516 | 51% | 2398 | 22% |
|  |  | P1 | 2364 | 41 | 204 | 47% | 2371 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2282 | 38 | 248 | 50% | 2284 | 19% |
|  |  | T1 | 2344 | 26 | 524 | 53% | 2313 | 23% |
|  |  | P1 | 2277 | 39 | 228 | 48% | 2296 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2074 | 24 | 644 | 52% | 2052 | 20% |
|  |  | P1 | 2013 | 41 | 236 | 50% | 2030 | 18% |
|  |  | E1 | 1936 | 34 | 324 | 46% | 1995 | 19% |