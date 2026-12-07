# Engine: Klak

Author: Daniele Marpino

Home: https://github.com/Spunc595/Klak

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-28 | 1455<sub>(+60) | 1609<sub>(+50) | 1643<sub>(+49) |  |
| 1.3.0 | 2026-11-16 | 1395<sub>(-48) | 1559<sub>(+50) | 1594<sub>(-76) |  |
| 1.2.0 | 2026-11-14 | 1443<sub>(+77) | 1509<sub>(0) | 1670<sub>(+74) |  |
| 1.1.0 | 2026-11-08 | 1366<sub>(+11) | 1509<sub>(+70) | 1596<sub>(+35) |  |
| 1.0.0 | 2026-11-06 | 1355 | 1439 | 1561 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-28 | 1473<sub>(+80) | 1596<sub>(+96) | 1681<sub>(+20) |  |
| 1.3.0 | 2026-11-16 | 1393<sub>(-16) | 1500<sub>(-51) | 1661<sub>(+42) |  |
| 1.2.0 | 2026-11-14 | 1409<sub>(+21) | 1551<sub>(-15) | 1619<sub>(+10) |  |
| 1.1.0 | 2026-11-08 | 1388<sub>(+143) | 1566<sub>(+89) | 1609<sub>(+46) |  |
| 1.0.0 | 2026-11-06 | 1245 | 1477 | 1563 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.0 | 2026-11-06 | 1245 | 1477 | 1563 |  |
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

Generated: 2026-12-07 06:37:48

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.1.0", "1.2.0", "1.3.0", "1.3.2"]
  y-axis "Elo Rating" 1200 --> 1700
  line "E1: STC (8.0+0.08s)" [1355, 1366, 1443, 1395, 1455]
  line "E1: LTC (60.0+0.60s)" [1439, 1509, 1509, 1559, 1609]
  line "E1: VLTC (2m24s+1.12s)" [1561, 1596, 1670, 1594, 1643]
  line "P1: STC (8.0+0.08s)" [1245, 1388, 1409, 1393, 1473]
  line "P1: LTC (60.0+0.60s)" [1477, 1566, 1551, 1500, 1596]
  line "P1: VLTC (2m24s+1.12s)" [1563, 1609, 1619, 1661, 1681]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1681 | 59 | 96 | 49% | 1693 | 25% |
|  |  | E1 | 1643 | 38 | 244 | 48% | 1658 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1596 | 39 | 230 | 44% | 1650 | 23% |
|  |  | E1 | 1609 | 34 | 320 | 53% | 1575 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1473 | 50 | 140 | 51% | 1466 | 23% |
|  |  | E1 | 1455 | 40 | 208 | 51% | 1442 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1594 | 43 | 188 | 49% | 1605 | 24% |
|  |  | P1 | 1661 | 59 | 96 | 51% | 1654 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1500 | 50 | 132 | 48% | 1517 | 27% |
|  |  | E1 | 1559 | 38 | 236 | 49% | 1577 | 22% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1393 | 54 | 116 | 51% | 1386 | 26% |
|  |  | E1 | 1395 | 43 | 186 | 44% | 1459 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1619 | 83 | 50 | 55% | 1571 | 22% |
|  |  | E1 | 1670 | 83 | 50 | 48% | 1690 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1551 | 73 | 66 | 51% | 1540 | 20% |
|  |  | E1 | 1509 | 55 | 122 | 52% | 1488 | 16% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1409 | 81 | 52 | 52% | 1396 | 23% |
|  |  | E1 | 1443 | 65 | 80 | 53% | 1420 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1609 | 46 | 166 | 53% | 1571 | 19% |
|  |  | E1 | 1596 | 37 | 268 | 49% | 1609 | 19% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1566 | 42 | 192 | 53% | 1540 | 24% |
|  |  | E1 | 1509 | 35 | 284 | 49% | 1516 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1388 | 38 | 250 | 57% | 1315 | 20% |
|  |  | E1 | 1366 | 38 | 252 | 47% | 1392 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1561 | 34 | 312 | 57% | 1428 | 34% |
|  |  | P1 | 1563 | 45 | 176 | 65% | 1357 | 36% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1439 | 35 | 280 | 60% | 1296 | 41% |
|  |  | P1 | 1477 | 42 | 212 | 60% | 1337 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1355 | 34 | 304 | 60% | 1216 | 38% |
|  |  | P1 | 1245 | 42 | 196 | 65% | 1053 | 38% |