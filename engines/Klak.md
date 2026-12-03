# Engine: Klak

Author: Daniele Marpino

Home: https://github.com/Spunc595/Klak

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-28 | 1499<sub>(+60) | 1642<sub>(+38) | 1712<sub>(+73) |  |
| 1.3.0 | 2026-11-16 | 1439<sub>(-47) | 1604<sub>(+50) | 1639<sub>(-78) |  |
| 1.2.0 | 2026-11-14 | 1486<sub>(+77) | 1554<sub>(-1) | 1717<sub>(+75) |  |
| 1.1.0 | 2026-11-08 | 1409<sub>(+12) | 1555<sub>(+74) | 1642<sub>(+37) |  |
| 1.0.0 | 2026-11-06 | 1397 | 1481 | 1605 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-28 | 1489<sub>(+107) | 1593<sub>(+65) | 1679<sub>(+18) |  |
| 1.3.0 | 2026-11-16 | 1382<sub>(-27) | 1528<sub>(-23) | 1661<sub>(+41) |  |
| 1.2.0 | 2026-11-14 | 1409<sub>(+20) | 1551<sub>(-15) | 1620<sub>(+11) |  |
| 1.1.0 | 2026-11-08 | 1389<sub>(+144) | 1566<sub>(+88) | 1609<sub>(+46) |  |
| 1.0.0 | 2026-11-06 | 1245 | 1478 | 1563 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.0 | 2026-11-06 | 1245 | 1478 | 1563 |  |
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

Generated: 2026-12-03 05:40:09

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.1.0", "1.2.0", "1.3.0", "1.3.2"]
  y-axis "Elo Rating" 1200 --> 1800
  line "E1: STC (8.0+0.08s)" [1397, 1409, 1486, 1439, 1499]
  line "E1: LTC (60.0+0.60s)" [1481, 1555, 1554, 1604, 1642]
  line "E1: VLTC (2m24s+1.12s)" [1605, 1642, 1717, 1639, 1712]
  line "P1: STC (8.0+0.08s)" [1245, 1389, 1409, 1382, 1489]
  line "P1: LTC (60.0+0.60s)" [1478, 1566, 1551, 1528, 1593]
  line "P1: VLTC (2m24s+1.12s)" [1563, 1609, 1620, 1661, 1679]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1712 | 44 | 184 | 50% | 1710 | 21% |
|  |  | P1 | 1679 | 59 | 96 | 49% | 1692 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1642 | 40 | 232 | 54% | 1600 | 17% |
|  |  | P1 | 1593 | 39 | 230 | 44% | 1647 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1499 | 41 | 204 | 51% | 1488 | 27% |
|  |  | P1 | 1489 | 52 | 128 | 53% | 1463 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1661 | 59 | 96 | 51% | 1652 | 26% |
|  |  | E1 | 1639 | 44 | 180 | 49% | 1654 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1528 | 53 | 120 | 51% | 1516 | 28% |
|  |  | E1 | 1604 | 39 | 232 | 48% | 1624 | 22% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1382 | 55 | 112 | 50% | 1388 | 26% |
|  |  | E1 | 1439 | 43 | 186 | 44% | 1504 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1620 | 83 | 50 | 55% | 1573 | 22% |
|  |  | E1 | 1717 | 83 | 50 | 48% | 1736 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1551 | 73 | 66 | 51% | 1542 | 20% |
|  |  | E1 | 1554 | 55 | 122 | 52% | 1532 | 16% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1409 | 81 | 52 | 52% | 1395 | 23% |
|  |  | E1 | 1486 | 65 | 80 | 53% | 1465 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1609 | 46 | 166 | 53% | 1571 | 19% |
|  |  | E1 | 1642 | 37 | 268 | 49% | 1655 | 19% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1566 | 42 | 192 | 53% | 1540 | 24% |
|  |  | E1 | 1555 | 35 | 284 | 49% | 1561 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1409 | 38 | 252 | 47% | 1435 | 22% |
|  |  | P1 | 1389 | 38 | 250 | 57% | 1316 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1563 | 45 | 176 | 65% | 1355 | 36% |
|  |  | E1 | 1605 | 34 | 312 | 57% | 1469 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1478 | 42 | 212 | 60% | 1337 | 31% |
|  |  | E1 | 1481 | 35 | 280 | 60% | 1334 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1245 | 42 | 196 | 65% | 1054 | 38% |
|  |  | E1 | 1397 | 34 | 304 | 60% | 1256 | 38% |