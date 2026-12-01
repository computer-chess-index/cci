# Engine: Liora

Author: Louis Simonet

Home: https://github.com/LFM57/liora-chess-engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.13 | 2026-11-19 | 2084<sub>(-29) | 2433<sub>(+46) | 2542<sub>(+57) |  |
| 11.0 | 2026-10-29 | 2113 | 2387 | 2485 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.13 | 2026-11-19 | 2191<sub>(+74) | 2411<sub>(+69) | 2492<sub>(+26) |  |
| 11.0 | 2026-10-29 | 2117 | 2342 | 2466 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.0 | 2026-10-29 | 2117 | 2342 | 2466 |  |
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

Generated: 2026-12-01 05:40:07

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["11.0", "11.13"]
  y-axis "Elo Rating" 2000 --> 2600
  line "E1: STC (8.0+0.08s)" [2113, 2084]
  line "E1: LTC (60.0+0.60s)" [2387, 2433]
  line "E1: VLTC (2m24s+1.12s)" [2485, 2542]
  line "P1: STC (8.0+0.08s)" [2117, 2191]
  line "P1: LTC (60.0+0.60s)" [2342, 2411]
  line "P1: VLTC (2m24s+1.12s)" [2466, 2492]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 11.13 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2542 | 40 | 232 | 52% | 2515 | 22% |
|  |  | P1 | 2492 | 51 | 128 | 51% | 2476 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2411 | 60 | 94 | 56% | 2349 | 29% |
|  |  | E1 | 2433 | 40 | 220 | 51% | 2418 | 21% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2191 | 52 | 132 | 52% | 2168 | 20% |
|  |  | E1 | 2084 | 44 | 182 | 51% | 2076 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 11.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2466 | 51 | 138 | 55% | 2414 | 21% |
|  |  | E1 | 2485 | 43 | 192 | 49% | 2493 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2342 | 60 | 102 | 50% | 2336 | 13% |
|  |  | E1 | 2387 | 36 | 296 | 44% | 2446 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2117 | 53 | 132 | 49% | 2124 | 15% |
|  |  | E1 | 2113 | 32 | 370 | 55% | 2060 | 15% |