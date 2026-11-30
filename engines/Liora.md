# Engine: Liora

Author: Louis Simonet

Home: https://github.com/LFM57/liora-chess-engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.13 | 2026-11-19 | 2084<sub>(-30) | 2431<sub>(+40) | 2542<sub>(+53) |  |
| 11.0 | 2026-10-29 | 2114 | 2391 | 2489 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.13 | 2026-11-19 | 2194<sub>(+74) | 2411<sub>(+69) | 2493<sub>(+25) |  |
| 11.0 | 2026-10-29 | 2120 | 2342 | 2468 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.0 | 2026-10-29 | 2120 | 2342 | 2468 |  |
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

Generated: 2026-11-30 05:40:00

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["11.0", "11.13"]
  y-axis "Elo Rating" 2000 --> 2600
  line "E1: STC (8.0+0.08s)" [2114, 2084]
  line "E1: LTC (60.0+0.60s)" [2391, 2431]
  line "E1: VLTC (2m24s+1.12s)" [2489, 2542]
  line "P1: STC (8.0+0.08s)" [2120, 2194]
  line "P1: LTC (60.0+0.60s)" [2342, 2411]
  line "P1: VLTC (2m24s+1.12s)" [2468, 2493]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 11.13 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2542 | 40 | 232 | 52% | 2515 | 22% |
|  |  | P1 | 2493 | 51 | 128 | 51% | 2477 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2431 | 40 | 220 | 51% | 2417 | 21% |
|  |  | P1 | 2411 | 60 | 94 | 56% | 2349 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2194 | 52 | 132 | 52% | 2172 | 20% |
|  |  | E1 | 2084 | 44 | 178 | 51% | 2076 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 11.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2468 | 51 | 138 | 55% | 2414 | 21% |
|  |  | E1 | 2489 | 44 | 184 | 50% | 2492 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2342 | 60 | 102 | 50% | 2336 | 13% |
|  |  | E1 | 2391 | 36 | 284 | 45% | 2450 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2120 | 53 | 132 | 49% | 2126 | 15% |
|  |  | E1 | 2114 | 32 | 368 | 55% | 2059 | 15% |