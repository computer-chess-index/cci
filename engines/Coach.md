# Engine: Coach

Author: Craig Ruddell

Home: https://github.com/sirslice71/Coach-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.1 | 2026-11-30 | 1195<sub>(-28) | 1548<sub>(+62) | 1662<sub>(0) |  |
| 1.0.0 | 2026-10-13 | 1223 | 1486 | 1662 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.1 | 2026-11-30 | 1292<sub>(+5) | 1585<sub>(+20) | 1712<sub>(-7) |  |
| 1.0.0 | 2026-10-13 | 1287 | 1565 | 1719 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.0 | 2026-10-13 | 1287 | 1565 | 1719 |  |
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

Generated: 2026-12-05 05:37:41

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.0.1"]
  y-axis "Elo Rating" 1100 --> 1800
  line "E1: STC (8.0+0.08s)" [1223, 1195]
  line "E1: LTC (60.0+0.60s)" [1486, 1548]
  line "E1: VLTC (2m24s+1.12s)" [1662, 1662]
  line "P1: STC (8.0+0.08s)" [1287, 1292]
  line "P1: LTC (60.0+0.60s)" [1565, 1585]
  line "P1: VLTC (2m24s+1.12s)" [1719, 1712]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1712 | 68 | 76 | 53% | 1686 | 18% |
|  |  | E1 | 1662 | 50 | 136 | 50% | 1662 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1585 | 54 | 124 | 52% | 1570 | 18% |
|  |  | E1 | 1548 | 38 | 256 | 54% | 1503 | 21% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1292 | 44 | 180 | 53% | 1258 | 21% |
|  |  | E1 | 1195 | 45 | 172 | 50% | 1193 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1662 | 40 | 232 | 43% | 1737 | 20% |
|  |  | P1 | 1719 | 44 | 184 | 55% | 1669 | 23% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1486 | 39 | 238 | 46% | 1528 | 21% |
|  |  | P1 | 1565 | 52 | 128 | 50% | 1571 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1223 | 43 | 200 | 46% | 1299 | 24% |
|  |  | P1 | 1287 | 43 | 192 | 46% | 1335 | 23% |