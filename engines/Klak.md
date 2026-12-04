# Engine: Klak

Author: Daniele Marpino

Home: https://github.com/Spunc595/Klak

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-28 | 1500<sub>(+61) | 1651<sub>(+46) | 1717<sub>(+77) |  |
| 1.3.0 | 2026-11-16 | 1439<sub>(-49) | 1605<sub>(+51) | 1640<sub>(-79) |  |
| 1.2.0 | 2026-11-14 | 1488<sub>(+79) | 1554<sub>(-1) | 1719<sub>(+76) |  |
| 1.1.0 | 2026-11-08 | 1409<sub>(+12) | 1555<sub>(+73) | 1643<sub>(+36) |  |
| 1.0.0 | 2026-11-06 | 1397 | 1482 | 1607 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-28 | 1482<sub>(+90) | 1592<sub>(+65) | 1679<sub>(+20) |  |
| 1.3.0 | 2026-11-16 | 1392<sub>(-16) | 1527<sub>(-24) | 1659<sub>(+39) |  |
| 1.2.0 | 2026-11-14 | 1408<sub>(+22) | 1551<sub>(-14) | 1620<sub>(+11) |  |
| 1.1.0 | 2026-11-08 | 1386<sub>(+143) | 1565<sub>(+88) | 1609<sub>(+47) |  |
| 1.0.0 | 2026-11-06 | 1243 | 1477 | 1562 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.0 | 2026-11-06 | 1243 | 1477 | 1562 |  |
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

Generated: 2026-12-04 05:39:41

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.1.0", "1.2.0", "1.3.0", "1.3.2"]
  y-axis "Elo Rating" 1200 --> 1800
  line "E1: STC (8.0+0.08s)" [1397, 1409, 1488, 1439, 1500]
  line "E1: LTC (60.0+0.60s)" [1482, 1555, 1554, 1605, 1651]
  line "E1: VLTC (2m24s+1.12s)" [1607, 1643, 1719, 1640, 1717]
  line "P1: STC (8.0+0.08s)" [1243, 1386, 1408, 1392, 1482]
  line "P1: LTC (60.0+0.60s)" [1477, 1565, 1551, 1527, 1592]
  line "P1: VLTC (2m24s+1.12s)" [1562, 1609, 1620, 1659, 1679]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1679 | 59 | 96 | 49% | 1692 | 25% |
|  |  | E1 | 1717 | 43 | 192 | 50% | 1713 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1651 | 35 | 300 | 53% | 1619 | 18% |
|  |  | P1 | 1592 | 39 | 230 | 44% | 1646 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1500 | 41 | 204 | 51% | 1488 | 27% |
|  |  | P1 | 1482 | 50 | 136 | 52% | 1465 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1659 | 59 | 96 | 51% | 1652 | 26% |
|  |  | E1 | 1640 | 44 | 180 | 49% | 1654 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1527 | 53 | 120 | 51% | 1516 | 28% |
|  |  | E1 | 1605 | 39 | 232 | 48% | 1624 | 22% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1392 | 54 | 116 | 51% | 1386 | 26% |
|  |  | E1 | 1439 | 43 | 186 | 44% | 1504 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1620 | 83 | 50 | 55% | 1574 | 22% |
|  |  | E1 | 1719 | 83 | 50 | 48% | 1737 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1551 | 73 | 66 | 51% | 1540 | 20% |
|  |  | E1 | 1554 | 55 | 122 | 52% | 1532 | 16% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1408 | 81 | 52 | 52% | 1393 | 23% |
|  |  | E1 | 1488 | 65 | 80 | 53% | 1466 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1609 | 46 | 166 | 53% | 1571 | 19% |
|  |  | E1 | 1643 | 37 | 268 | 49% | 1655 | 19% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1565 | 42 | 192 | 53% | 1539 | 24% |
|  |  | E1 | 1555 | 35 | 284 | 49% | 1562 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1386 | 38 | 250 | 57% | 1315 | 20% |
|  |  | E1 | 1409 | 38 | 252 | 47% | 1435 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1562 | 45 | 176 | 65% | 1355 | 36% |
|  |  | E1 | 1607 | 34 | 312 | 57% | 1470 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1477 | 42 | 212 | 60% | 1337 | 31% |
|  |  | E1 | 1482 | 35 | 280 | 60% | 1335 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1243 | 42 | 196 | 65% | 1053 | 38% |
|  |  | E1 | 1397 | 34 | 304 | 60% | 1256 | 38% |