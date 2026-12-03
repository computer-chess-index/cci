# Engine: Liora

Author: Louis Simonet

Home: https://github.com/LFM57/liora-chess-engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.13 | 2026-11-19 | 2083<sub>(-28) | 2429<sub>(+45) | 2538<sub>(+85) |  |
| 11.0 | 2026-10-29 | 2111 | 2384 | 2453 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.13 | 2026-11-19 | 2191<sub>(+76) | 2400<sub>(+71) | 2493<sub>(+27) |  |
| 11.0 | 2026-10-29 | 2115 | 2329 | 2466 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.0 | 2026-10-29 | 2115 | 2329 | 2466 |  |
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

Generated: 2026-12-03 05:40:41

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["11.0", "11.13"]
  y-axis "Elo Rating" 2000 --> 2600
  line "E1: STC (8.0+0.08s)" [2111, 2083]
  line "E1: LTC (60.0+0.60s)" [2384, 2429]
  line "E1: VLTC (2m24s+1.12s)" [2453, 2538]
  line "P1: STC (8.0+0.08s)" [2115, 2191]
  line "P1: LTC (60.0+0.60s)" [2329, 2400]
  line "P1: VLTC (2m24s+1.12s)" [2466, 2493]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 11.13 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2538 | 40 | 232 | 52% | 2512 | 22% |
|  |  | P1 | 2493 | 51 | 128 | 51% | 2477 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2429 | 40 | 220 | 51% | 2414 | 21% |
|  |  | P1 | 2400 | 58 | 102 | 54% | 2352 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2191 | 50 | 140 | 52% | 2169 | 19% |
|  |  | E1 | 2083 | 44 | 182 | 51% | 2076 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 11.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2466 | 50 | 142 | 55% | 2415 | 20% |
|  |  | E1 | 2453 | 36 | 276 | 48% | 2477 | 16% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2329 | 57 | 114 | 49% | 2336 | 14% |
|  |  | E1 | 2384 | 35 | 308 | 45% | 2439 | 14% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2115 | 53 | 132 | 49% | 2122 | 15% |
|  |  | E1 | 2111 | 32 | 370 | 55% | 2059 | 15% |