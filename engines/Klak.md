# Engine: Klak

Author: Daniele Marpino

Home: https://github.com/Spunc595/Klak

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-28 | 1528<sub>(+89) | 1624<sub>(+22) | 1709<sub>(+70) |  |
| 1.3.0 | 2026-11-16 | 1439<sub>(-49) | 1602<sub>(+49) | 1639<sub>(-77) |  |
| 1.2.0 | 2026-11-14 | 1488<sub>(+79) | 1553<sub>(-2) | 1716<sub>(+76) |  |
| 1.1.0 | 2026-11-08 | 1409<sub>(+12) | 1555<sub>(+73) | 1640<sub>(+35) |  |
| 1.0.0 | 2026-11-06 | 1397 | 1482 | 1605 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-28 | 1465<sub>(+80) | 1693<sub>(+161) | 1698<sub>(+35) |  |
| 1.3.0 | 2026-11-16 | 1385<sub>(-33) | 1532<sub>(-25) | 1663<sub>(+38) |  |
| 1.2.0 | 2026-11-14 | 1418<sub>(+27) | 1557<sub>(-14) | 1625<sub>(+12) |  |
| 1.1.0 | 2026-11-08 | 1391<sub>(+141) | 1571<sub>(+89) | 1613<sub>(+46) |  |
| 1.0.0 | 2026-11-06 | 1250 | 1482 | 1567 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.0 | 2026-11-06 | 1250 | 1482 | 1567 |  |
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

Generated: 2026-11-30 05:39:30

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.1.0", "1.2.0", "1.3.0", "1.3.2"]
  y-axis "Elo Rating" 1200 --> 1800
  line "E1: STC (8.0+0.08s)" [1397, 1409, 1488, 1439, 1528]
  line "E1: LTC (60.0+0.60s)" [1482, 1555, 1553, 1602, 1624]
  line "E1: VLTC (2m24s+1.12s)" [1605, 1640, 1716, 1639, 1709]
  line "P1: STC (8.0+0.08s)" [1250, 1391, 1418, 1385, 1465]
  line "P1: LTC (60.0+0.60s)" [1482, 1571, 1557, 1532, 1693]
  line "P1: VLTC (2m24s+1.12s)" [1567, 1613, 1625, 1663, 1698]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1709 | 50 | 140 | 50% | 1710 | 22% |
|  |  | P1 | 1698 | 62 | 90 | 51% | 1696 | 23% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1624 | 43 | 196 | 53% | 1590 | 18% |
|  |  | P1 | 1693 | 55 | 112 | 51% | 1682 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1528 | 52 | 126 | 54% | 1490 | 27% |
|  |  | P1 | 1465 | 63 | 84 | 51% | 1453 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1663 | 59 | 96 | 51% | 1656 | 26% |
|  |  | E1 | 1639 | 44 | 180 | 49% | 1654 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1532 | 53 | 116 | 51% | 1520 | 28% |
|  |  | E1 | 1602 | 40 | 224 | 48% | 1623 | 22% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1385 | 55 | 112 | 50% | 1391 | 26% |
|  |  | E1 | 1439 | 43 | 186 | 44% | 1503 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1625 | 83 | 50 | 55% | 1578 | 22% |
|  |  | E1 | 1716 | 83 | 50 | 48% | 1736 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1557 | 73 | 66 | 51% | 1547 | 20% |
|  |  | E1 | 1553 | 55 | 122 | 52% | 1532 | 16% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1418 | 81 | 52 | 52% | 1401 | 23% |
|  |  | E1 | 1488 | 65 | 80 | 53% | 1465 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1613 | 46 | 166 | 53% | 1577 | 19% |
|  |  | E1 | 1640 | 37 | 268 | 49% | 1654 | 19% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1571 | 42 | 192 | 53% | 1544 | 24% |
|  |  | E1 | 1555 | 35 | 284 | 49% | 1561 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1409 | 38 | 252 | 47% | 1435 | 22% |
|  |  | P1 | 1391 | 38 | 250 | 57% | 1319 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1567 | 45 | 176 | 65% | 1361 | 36% |
|  |  | E1 | 1605 | 34 | 312 | 57% | 1469 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1482 | 42 | 212 | 60% | 1341 | 31% |
|  |  | E1 | 1482 | 35 | 280 | 60% | 1334 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1250 | 42 | 196 | 65% | 1058 | 38% |
|  |  | E1 | 1397 | 34 | 304 | 60% | 1256 | 38% |