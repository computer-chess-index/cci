# Engine: Coach

Author: Craig Ruddell

Home: https://github.com/sirslice71/Coach-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.1 | 2026-11-30 | 1234<sub>(-32) | 1598<sub>(+66) | 1709<sub>(0) |  |
| 1.0.0 | 2026-10-13 | 1266 | 1532 | 1709 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.1 | 2026-11-30 | 1277<sub>(-7) | 1582<sub>(+19) | 1709<sub>(-7) |  |
| 1.0.0 | 2026-10-13 | 1284 | 1563 | 1716 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.0 | 2026-10-13 | 1284 | 1563 | 1716 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Coach+<version>&body=###%20Engine%20name%0ACoach%0A%0A###%20Version%0A1.0.1" target="_blank">Submit new version</a>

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

Generated: 2026-12-04 05:37:41

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.0.1"]
  y-axis "Elo Rating" 1200 --> 1800
  line "E1: STC (8.0+0.08s)" [1266, 1234]
  line "E1: LTC (60.0+0.60s)" [1532, 1598]
  line "E1: VLTC (2m24s+1.12s)" [1709, 1709]
  line "P1: STC (8.0+0.08s)" [1284, 1277]
  line "P1: LTC (60.0+0.60s)" [1563, 1582]
  line "P1: VLTC (2m24s+1.12s)" [1716, 1709]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1709 | 68 | 76 | 53% | 1683 | 18% |
|  |  | E1 | 1709 | 50 | 136 | 50% | 1708 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1582 | 54 | 124 | 52% | 1569 | 18% |
|  |  | E1 | 1598 | 41 | 216 | 56% | 1538 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1234 | 48 | 152 | 50% | 1231 | 20% |
|  |  | P1 | 1277 | 51 | 140 | 54% | 1241 | 19% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1716 | 44 | 184 | 55% | 1667 | 23% |
|  |  | E1 | 1709 | 40 | 232 | 43% | 1783 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1563 | 52 | 128 | 50% | 1570 | 25% |
|  |  | E1 | 1532 | 39 | 238 | 46% | 1574 | 21% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1284 | 43 | 192 | 46% | 1332 | 23% |
|  |  | E1 | 1266 | 43 | 200 | 46% | 1342 | 24% |