# Engine: Klak

Author: Daniele Marpino

Home: https://github.com/Spunc595/Klak

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-28 | 1523<sub>(+84) | 1642<sub>(+42) | 1708<sub>(+68) |  |
| 1.3.0 | 2026-11-16 | 1439<sub>(-49) | 1600<sub>(+46) | 1640<sub>(-77) |  |
| 1.2.0 | 2026-11-14 | 1488<sub>(+77) | 1554<sub>(-3) | 1717<sub>(+75) |  |
| 1.1.0 | 2026-11-08 | 1411<sub>(+12) | 1557<sub>(+75) | 1642<sub>(+35) |  |
| 1.0.0 | 2026-11-06 | 1399 | 1482 | 1607 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-28 | 1488<sub>(+107) | 1690<sub>(+160) | 1692<sub>(+31) |  |
| 1.3.0 | 2026-11-16 | 1381<sub>(-31) | 1530<sub>(-24) | 1661<sub>(+40) |  |
| 1.2.0 | 2026-11-14 | 1412<sub>(+23) | 1554<sub>(-13) | 1621<sub>(+10) |  |
| 1.1.0 | 2026-11-08 | 1389<sub>(+143) | 1567<sub>(+89) | 1611<sub>(+46) |  |
| 1.0.0 | 2026-11-06 | 1246 | 1478 | 1565 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.0 | 2026-11-06 | 1246 | 1478 | 1565 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Klak+<version>&body=###%20Engine%20name%0AKlak%0A%0A###%20Version%0A1.3.2" target="_blank">Submit new version</a>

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

Generated: 2026-12-01 05:39:38

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.1.0", "1.2.0", "1.3.0", "1.3.2"]
  y-axis "Elo Rating" 1200 --> 1800
  line "E1: STC (8.0+0.08s)" [1399, 1411, 1488, 1439, 1523]
  line "E1: LTC (60.0+0.60s)" [1482, 1557, 1554, 1600, 1642]
  line "E1: VLTC (2m24s+1.12s)" [1607, 1642, 1717, 1640, 1708]
  line "P1: STC (8.0+0.08s)" [1246, 1389, 1412, 1381, 1488]
  line "P1: LTC (60.0+0.60s)" [1478, 1567, 1554, 1530, 1690]
  line "P1: VLTC (2m24s+1.12s)" [1565, 1611, 1621, 1661, 1692]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1708 | 45 | 172 | 50% | 1709 | 20% |
|  |  | P1 | 1692 | 61 | 92 | 50% | 1693 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1642 | 40 | 232 | 54% | 1600 | 17% |
|  |  | P1 | 1690 | 55 | 112 | 51% | 1679 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1488 | 55 | 116 | 53% | 1459 | 22% |
|  |  | E1 | 1523 | 47 | 150 | 53% | 1492 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1661 | 59 | 96 | 51% | 1654 | 26% |
|  |  | E1 | 1640 | 44 | 180 | 49% | 1654 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1530 | 53 | 116 | 51% | 1519 | 28% |
|  |  | E1 | 1600 | 39 | 228 | 48% | 1624 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1381 | 55 | 112 | 50% | 1386 | 26% |
|  |  | E1 | 1439 | 43 | 186 | 44% | 1504 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1621 | 83 | 50 | 55% | 1574 | 22% |
|  |  | E1 | 1717 | 83 | 50 | 48% | 1736 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1554 | 73 | 66 | 51% | 1543 | 20% |
|  |  | E1 | 1554 | 55 | 122 | 52% | 1532 | 16% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1412 | 81 | 52 | 52% | 1396 | 23% |
|  |  | E1 | 1488 | 65 | 80 | 53% | 1466 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1611 | 46 | 166 | 53% | 1573 | 19% |
|  |  | E1 | 1642 | 37 | 268 | 49% | 1655 | 19% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1557 | 35 | 284 | 49% | 1562 | 23% |
|  |  | P1 | 1567 | 42 | 192 | 53% | 1542 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1411 | 38 | 252 | 47% | 1435 | 22% |
|  |  | P1 | 1389 | 38 | 250 | 57% | 1316 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1565 | 45 | 176 | 65% | 1358 | 36% |
|  |  | E1 | 1607 | 34 | 312 | 57% | 1470 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1478 | 42 | 212 | 60% | 1338 | 31% |
|  |  | E1 | 1482 | 35 | 280 | 60% | 1335 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1246 | 42 | 196 | 65% | 1056 | 38% |
|  |  | E1 | 1399 | 34 | 304 | 60% | 1256 | 38% |