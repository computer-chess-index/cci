# Engine: LittleWing

Author: Vincent Ollivier

Home: https://github.com/vinc/littlewing

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.8.1 | 2026-10-17 | 1940<sub>(+7) | 2260<sub>(-19) | 2367<sub>(+40) |  |
| 0.8.0 | 2026-03-03 | 1933 | 2279 | 2327 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.8.1 | 2026-10-17 | 2002<sub>(-5) | 2302<sub>(+31) | 2344<sub>(-14) |  |
| 0.8.0 | 2026-03-03 | 2007 | 2271 | 2358 |  |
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

Generated: 2026-12-06 09:16:20

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.8.0", "0.8.1"]
  y-axis "Elo Rating" 1900 --> 2400
  line "E1: STC (8.0+0.08s)" [1933, 1940]
  line "E1: LTC (60.0+0.60s)" [2279, 2260]
  line "E1: VLTC (2m24s+1.12s)" [2327, 2367]
  line "P1: STC (8.0+0.08s)" [2007, 2002]
  line "P1: LTC (60.0+0.60s)" [2271, 2302]
  line "P1: VLTC (2m24s+1.12s)" [2358, 2344]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.8.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2344 | 44 | 186 | 48% | 2385 | 20% |
|  |  | E1 | 2367 | 33 | 320 | 53% | 2322 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2260 | 33 | 324 | 50% | 2244 | 20% |
|  |  | P1 | 2302 | 45 | 174 | 47% | 2323 | 21% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1940 | 34 | 332 | 50% | 1933 | 16% |
|  |  | P1 | 2002 | 39 | 244 | 49% | 2012 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2407 | 26 | 516 | 51% | 2398 | 22% |
|  |  | P1 | 2358 | 41 | 204 | 47% | 2364 | 25% |
|  |  | E1 | 2327 | 38 | 252 | 50% | 2325 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2344 | 26 | 524 | 53% | 2313 | 23% |
|  |  | P1 | 2271 | 39 | 228 | 48% | 2290 | 26% |
|  |  | E1 | 2279 | 38 | 252 | 50% | 2283 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2074 | 24 | 644 | 52% | 2052 | 20% |
|  |  | P1 | 2007 | 40 | 240 | 50% | 2024 | 18% |
|  |  | E1 | 1933 | 34 | 324 | 46% | 1993 | 19% |