# Engine: Klak

Author: Daniele Marpino

Home: https://github.com/Spunc595/Klak

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-28 | 1509<sub>(+71) | 1640<sub>(+42) | 1715<sub>(+76) |  |
| 1.3.0 | 2026-11-16 | 1438<sub>(-48) | 1598<sub>(+45) | 1639<sub>(-77) |  |
| 1.2.0 | 2026-11-14 | 1486<sub>(+77) | 1553<sub>(-2) | 1716<sub>(+76) |  |
| 1.1.0 | 2026-11-08 | 1409<sub>(+12) | 1555<sub>(+74) | 1640<sub>(+35) |  |
| 1.0.0 | 2026-11-06 | 1397 | 1481 | 1605 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-28 | 1484<sub>(+106) | 1600<sub>(+74) | 1688<sub>(+29) |  |
| 1.3.0 | 2026-11-16 | 1378<sub>(-31) | 1526<sub>(-24) | 1659<sub>(+39) |  |
| 1.2.0 | 2026-11-14 | 1409<sub>(+23) | 1550<sub>(-15) | 1620<sub>(+12) |  |
| 1.1.0 | 2026-11-08 | 1386<sub>(+143) | 1565<sub>(+89) | 1608<sub>(+47) |  |
| 1.0.0 | 2026-11-06 | 1243 | 1476 | 1561 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.0 | 2026-11-06 | 1243 | 1476 | 1561 |  |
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

Generated: 2026-12-02 05:39:39

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.1.0", "1.2.0", "1.3.0", "1.3.2"]
  y-axis "Elo Rating" 1200 --> 1800
  line "E1: STC (8.0+0.08s)" [1397, 1409, 1486, 1438, 1509]
  line "E1: LTC (60.0+0.60s)" [1481, 1555, 1553, 1598, 1640]
  line "E1: VLTC (2m24s+1.12s)" [1605, 1640, 1716, 1639, 1715]
  line "P1: STC (8.0+0.08s)" [1243, 1386, 1409, 1378, 1484]
  line "P1: LTC (60.0+0.60s)" [1476, 1565, 1550, 1526, 1600]
  line "P1: VLTC (2m24s+1.12s)" [1561, 1608, 1620, 1659, 1688]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1715 | 45 | 176 | 51% | 1708 | 20% |
|  |  | P1 | 1688 | 61 | 92 | 50% | 1690 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1600 | 40 | 222 | 45% | 1647 | 23% |
|  |  | E1 | 1640 | 40 | 232 | 54% | 1600 | 17% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1484 | 55 | 116 | 53% | 1455 | 22% |
|  |  | E1 | 1509 | 44 | 174 | 52% | 1490 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1659 | 59 | 96 | 51% | 1651 | 26% |
|  |  | E1 | 1639 | 44 | 180 | 49% | 1652 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1526 | 53 | 116 | 51% | 1513 | 28% |
|  |  | E1 | 1598 | 39 | 228 | 48% | 1623 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1378 | 55 | 112 | 50% | 1384 | 26% |
|  |  | E1 | 1438 | 43 | 186 | 44% | 1503 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1620 | 83 | 50 | 55% | 1573 | 22% |
|  |  | E1 | 1716 | 83 | 50 | 48% | 1735 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1550 | 73 | 66 | 51% | 1539 | 20% |
|  |  | E1 | 1553 | 55 | 122 | 52% | 1531 | 16% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1409 | 81 | 52 | 52% | 1393 | 23% |
|  |  | E1 | 1486 | 65 | 80 | 53% | 1465 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1640 | 37 | 268 | 49% | 1654 | 19% |
|  |  | P1 | 1608 | 46 | 166 | 53% | 1570 | 19% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1555 | 35 | 284 | 49% | 1561 | 23% |
|  |  | P1 | 1565 | 42 | 192 | 53% | 1539 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1409 | 38 | 252 | 47% | 1434 | 22% |
|  |  | P1 | 1386 | 38 | 250 | 57% | 1314 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1561 | 45 | 176 | 65% | 1354 | 36% |
|  |  | E1 | 1605 | 34 | 312 | 57% | 1469 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1476 | 42 | 212 | 60% | 1335 | 31% |
|  |  | E1 | 1481 | 35 | 280 | 60% | 1334 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1243 | 42 | 196 | 65% | 1053 | 38% |
|  |  | E1 | 1397 | 34 | 304 | 60% | 1254 | 38% |