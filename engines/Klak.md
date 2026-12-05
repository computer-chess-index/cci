# Engine: Klak

Author: Daniele Marpino

Home: https://github.com/Spunc595/Klak

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-28 | 1454<sub>(+61) | 1605<sub>(+47) | 1670<sub>(+77) |  |
| 1.3.0 | 2026-11-16 | 1393<sub>(-49) | 1558<sub>(+50) | 1593<sub>(-80) |  |
| 1.2.0 | 2026-11-14 | 1442<sub>(+77) | 1508<sub>(-1) | 1673<sub>(+77) |  |
| 1.1.0 | 2026-11-08 | 1365<sub>(+10) | 1509<sub>(+71) | 1596<sub>(+35) |  |
| 1.0.0 | 2026-11-06 | 1355 | 1438 | 1561 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-28 | 1476<sub>(+81) | 1594<sub>(+64) | 1682<sub>(+20) |  |
| 1.3.0 | 2026-11-16 | 1395<sub>(-13) | 1530<sub>(-23) | 1662<sub>(+42) |  |
| 1.2.0 | 2026-11-14 | 1408<sub>(+19) | 1553<sub>(-14) | 1620<sub>(+9) |  |
| 1.1.0 | 2026-11-08 | 1389<sub>(+143) | 1567<sub>(+87) | 1611<sub>(+46) |  |
| 1.0.0 | 2026-11-06 | 1246 | 1480 | 1565 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.0 | 2026-11-06 | 1246 | 1480 | 1565 |  |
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

Generated: 2026-12-05 05:39:40

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.1.0", "1.2.0", "1.3.0", "1.3.2"]
  y-axis "Elo Rating" 1200 --> 1700
  line "E1: STC (8.0+0.08s)" [1355, 1365, 1442, 1393, 1454]
  line "E1: LTC (60.0+0.60s)" [1438, 1509, 1508, 1558, 1605]
  line "E1: VLTC (2m24s+1.12s)" [1561, 1596, 1673, 1593, 1670]
  line "P1: STC (8.0+0.08s)" [1246, 1389, 1408, 1395, 1476]
  line "P1: LTC (60.0+0.60s)" [1480, 1567, 1553, 1530, 1594]
  line "P1: VLTC (2m24s+1.12s)" [1565, 1611, 1620, 1662, 1682]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1682 | 59 | 96 | 49% | 1693 | 25% |
|  |  | E1 | 1670 | 43 | 192 | 50% | 1666 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1594 | 39 | 230 | 44% | 1650 | 23% |
|  |  | E1 | 1605 | 34 | 308 | 53% | 1573 | 18% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1476 | 50 | 140 | 51% | 1467 | 23% |
|  |  | E1 | 1454 | 40 | 208 | 51% | 1442 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1593 | 43 | 184 | 49% | 1607 | 24% |
|  |  | P1 | 1662 | 59 | 96 | 51% | 1654 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1530 | 53 | 120 | 51% | 1519 | 28% |
|  |  | E1 | 1558 | 39 | 232 | 48% | 1577 | 22% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1395 | 54 | 116 | 51% | 1388 | 26% |
|  |  | E1 | 1393 | 43 | 186 | 44% | 1458 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1620 | 83 | 50 | 55% | 1573 | 22% |
|  |  | E1 | 1673 | 83 | 50 | 48% | 1692 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1553 | 73 | 66 | 51% | 1542 | 20% |
|  |  | E1 | 1508 | 55 | 122 | 52% | 1486 | 16% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1408 | 81 | 52 | 52% | 1395 | 23% |
|  |  | E1 | 1442 | 65 | 80 | 53% | 1420 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1611 | 46 | 166 | 53% | 1573 | 19% |
|  |  | E1 | 1596 | 37 | 268 | 49% | 1609 | 19% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1567 | 42 | 192 | 53% | 1542 | 24% |
|  |  | E1 | 1509 | 35 | 284 | 49% | 1515 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1389 | 38 | 250 | 57% | 1318 | 20% |
|  |  | E1 | 1365 | 38 | 252 | 47% | 1391 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1561 | 34 | 312 | 57% | 1427 | 34% |
|  |  | P1 | 1565 | 45 | 176 | 65% | 1358 | 36% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1438 | 35 | 280 | 60% | 1295 | 41% |
|  |  | P1 | 1480 | 42 | 212 | 60% | 1338 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1355 | 34 | 304 | 60% | 1216 | 38% |
|  |  | P1 | 1246 | 42 | 196 | 65% | 1056 | 38% |