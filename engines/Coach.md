# Engine: Coach

Author: Craig Ruddell

Home: https://github.com/sirslice71/Coach-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.1 | 2026-11-30 | 1196<sub>(-28) | 1548<sub>(+62) | 1667<sub>(+5) |  |
| 1.0.0 | 2026-10-13 | 1224 | 1486 | 1662 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.1 | 2026-11-30 | 1288<sub>(+4) | 1584<sub>(+15) | 1710<sub>(-7) |  |
| 1.0.0 | 2026-10-13 | 1284 | 1569 | 1717 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.0 | 2026-10-13 | 1284 | 1569 | 1717 |  |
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

Generated: 2026-12-07 06:03:48

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.0.1"]
  y-axis "Elo Rating" 1100 --> 1800
  line "E1: STC (8.0+0.08s)" [1224, 1196]
  line "E1: LTC (60.0+0.60s)" [1486, 1548]
  line "E1: VLTC (2m24s+1.12s)" [1662, 1667]
  line "P1: STC (8.0+0.08s)" [1284, 1288]
  line "P1: LTC (60.0+0.60s)" [1569, 1584]
  line "P1: VLTC (2m24s+1.12s)" [1717, 1710]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1710 | 68 | 76 | 53% | 1685 | 18% |
|  |  | E1 | 1667 | 44 | 176 | 50% | 1666 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1584 | 54 | 124 | 52% | 1569 | 18% |
|  |  | E1 | 1548 | 37 | 256 | 54% | 1503 | 21% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1288 | 44 | 180 | 53% | 1254 | 21% |
|  |  | E1 | 1196 | 45 | 172 | 50% | 1193 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1662 | 40 | 232 | 43% | 1736 | 20% |
|  |  | P1 | 1717 | 44 | 184 | 55% | 1669 | 23% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1486 | 39 | 238 | 46% | 1528 | 21% |
|  |  | P1 | 1569 | 51 | 132 | 50% | 1571 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1224 | 43 | 200 | 46% | 1299 | 24% |
|  |  | P1 | 1284 | 43 | 192 | 46% | 1332 | 23% |