# Engine: Liora

Author: Louis Simonet

Home: https://github.com/LFM57/liora-chess-engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.13 | 2026-11-19 | 2034<sub>(-30) | 2383<sub>(+37) | 2492<sub>(+84) |  |
| 11.0 | 2026-10-29 | 2064 | 2346 | 2408 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.13 | 2026-11-19 | 2187<sub>(+70) | 2408<sub>(+85) | 2492<sub>(+27) |  |
| 11.0 | 2026-10-29 | 2117 | 2323 | 2465 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.0 | 2026-10-29 | 2117 | 2323 | 2465 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Liora+<version>&body=###%20Engine%20name%0ALiora%0A%0A###%20Version%0A11.13" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 09:15:46

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["11.0", "11.13"]
  y-axis "Elo Rating" 2000 --> 2500
  line "E1: STC (8.0+0.08s)" [2064, 2034]
  line "E1: LTC (60.0+0.60s)" [2346, 2383]
  line "E1: VLTC (2m24s+1.12s)" [2408, 2492]
  line "P1: STC (8.0+0.08s)" [2117, 2187]
  line "P1: LTC (60.0+0.60s)" [2323, 2408]
  line "P1: VLTC (2m24s+1.12s)" [2465, 2492]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 11.13 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2492 | 51 | 128 | 51% | 2475 | 30% |
|  |  | E1 | 2492 | 38 | 248 | 52% | 2468 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2408 | 57 | 106 | 55% | 2353 | 27% |
|  |  | E1 | 2383 | 40 | 220 | 51% | 2368 | 21% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2187 | 50 | 140 | 52% | 2165 | 19% |
|  |  | E1 | 2034 | 44 | 182 | 51% | 2028 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 11.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2465 | 50 | 142 | 55% | 2412 | 20% |
|  |  | E1 | 2408 | 36 | 280 | 48% | 2430 | 16% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2323 | 54 | 130 | 49% | 2329 | 12% |
|  |  | E1 | 2346 | 34 | 324 | 46% | 2390 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2117 | 51 | 140 | 50% | 2120 | 15% |
|  |  | E1 | 2064 | 31 | 402 | 54% | 2017 | 14% |