# Engine: Coach

Author: Craig Ruddell

Home: https://github.com/sirslice71/Coach-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.1 | 2026-11-30 | 1193<sub>(-27) | 1546<sub>(+62) | 1659<sub>(-2) |  |
| 1.0.0 | 2026-10-13 | 1220 | 1484 | 1661 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.1 | 2026-11-30 | 1284<sub>(+6) | 1578<sub>(+15) | 1706<sub>(-7) |  |
| 1.0.0 | 2026-10-13 | 1278 | 1563 | 1713 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.0 | 2026-10-13 | 1278 | 1563 | 1713 |  |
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

Generated: 2026-12-06 05:38:23

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.0.1"]
  y-axis "Elo Rating" 1100 --> 1800
  line "E1: STC (8.0+0.08s)" [1220, 1193]
  line "E1: LTC (60.0+0.60s)" [1484, 1546]
  line "E1: VLTC (2m24s+1.12s)" [1661, 1659]
  line "P1: STC (8.0+0.08s)" [1278, 1284]
  line "P1: LTC (60.0+0.60s)" [1563, 1578]
  line "P1: VLTC (2m24s+1.12s)" [1713, 1706]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1706 | 68 | 76 | 53% | 1679 | 18% |
|  |  | E1 | 1659 | 50 | 136 | 50% | 1659 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1578 | 54 | 124 | 52% | 1565 | 18% |
|  |  | E1 | 1546 | 38 | 256 | 54% | 1500 | 21% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1284 | 44 | 180 | 53% | 1250 | 21% |
|  |  | E1 | 1193 | 45 | 172 | 50% | 1191 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1713 | 44 | 184 | 55% | 1663 | 23% |
|  |  | E1 | 1661 | 40 | 232 | 43% | 1735 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1484 | 39 | 238 | 46% | 1526 | 21% |
|  |  | P1 | 1563 | 51 | 132 | 50% | 1566 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1220 | 43 | 200 | 46% | 1296 | 24% |
|  |  | P1 | 1278 | 43 | 192 | 46% | 1327 | 23% |