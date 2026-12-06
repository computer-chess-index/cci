# Engine: Klak

Author: Daniele Marpino

Home: https://github.com/Spunc595/Klak

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-28 | 1451<sub>(+60) | 1604<sub>(+47) | 1667<sub>(+77) |  |
| 1.3.0 | 2026-11-16 | 1391<sub>(-48) | 1557<sub>(+52) | 1590<sub>(-80) |  |
| 1.2.0 | 2026-11-14 | 1439<sub>(+77) | 1505<sub>(-2) | 1670<sub>(+77) |  |
| 1.1.0 | 2026-11-08 | 1362<sub>(+9) | 1507<sub>(+72) | 1593<sub>(+35) |  |
| 1.0.0 | 2026-11-06 | 1353 | 1435 | 1558 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-28 | 1467<sub>(+79) | 1589<sub>(+88) | 1677<sub>(+21) |  |
| 1.3.0 | 2026-11-16 | 1388<sub>(-15) | 1501<sub>(-45) | 1656<sub>(+41) |  |
| 1.2.0 | 2026-11-14 | 1403<sub>(+21) | 1546<sub>(-15) | 1615<sub>(+10) |  |
| 1.1.0 | 2026-11-08 | 1382<sub>(+143) | 1561<sub>(+89) | 1605<sub>(+47) |  |
| 1.0.0 | 2026-11-06 | 1239 | 1472 | 1558 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.0 | 2026-11-06 | 1239 | 1472 | 1558 |  |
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

Generated: 2026-12-06 09:11:42

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "1.1.0", "1.2.0", "1.3.0", "1.3.2"]
  y-axis "Elo Rating" 1200 --> 1700
  line "E1: STC (8.0+0.08s)" [1353, 1362, 1439, 1391, 1451]
  line "E1: LTC (60.0+0.60s)" [1435, 1507, 1505, 1557, 1604]
  line "E1: VLTC (2m24s+1.12s)" [1558, 1593, 1670, 1590, 1667]
  line "P1: STC (8.0+0.08s)" [1239, 1382, 1403, 1388, 1467]
  line "P1: LTC (60.0+0.60s)" [1472, 1561, 1546, 1501, 1589]
  line "P1: VLTC (2m24s+1.12s)" [1558, 1605, 1615, 1656, 1677]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1677 | 59 | 96 | 49% | 1688 | 25% |
|  |  | E1 | 1667 | 43 | 192 | 50% | 1665 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1604 | 34 | 308 | 53% | 1570 | 18% |
|  |  | P1 | 1589 | 39 | 230 | 44% | 1643 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1451 | 40 | 208 | 51% | 1439 | 28% |
|  |  | P1 | 1467 | 50 | 140 | 51% | 1461 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1656 | 59 | 96 | 51% | 1648 | 26% |
|  |  | E1 | 1590 | 43 | 184 | 49% | 1604 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1501 | 51 | 128 | 49% | 1512 | 27% |
|  |  | E1 | 1557 | 39 | 236 | 49% | 1574 | 22% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1388 | 54 | 116 | 51% | 1381 | 26% |
|  |  | E1 | 1391 | 43 | 186 | 44% | 1455 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1615 | 83 | 50 | 55% | 1566 | 22% |
|  |  | E1 | 1670 | 83 | 50 | 48% | 1689 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1546 | 73 | 66 | 51% | 1536 | 20% |
|  |  | E1 | 1505 | 55 | 122 | 52% | 1484 | 16% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1403 | 81 | 52 | 52% | 1389 | 23% |
|  |  | E1 | 1439 | 65 | 80 | 53% | 1418 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1605 | 46 | 166 | 53% | 1567 | 19% |
|  |  | E1 | 1593 | 37 | 268 | 49% | 1607 | 19% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1561 | 42 | 192 | 53% | 1535 | 24% |
|  |  | E1 | 1507 | 35 | 284 | 49% | 1512 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1382 | 38 | 250 | 57% | 1310 | 20% |
|  |  | E1 | 1362 | 38 | 252 | 47% | 1388 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1558 | 45 | 176 | 65% | 1351 | 36% |
|  |  | E1 | 1558 | 34 | 312 | 57% | 1426 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1472 | 42 | 212 | 60% | 1331 | 31% |
|  |  | E1 | 1435 | 35 | 280 | 60% | 1292 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1239 | 42 | 196 | 65% | 1049 | 38% |
|  |  | E1 | 1353 | 34 | 304 | 60% | 1214 | 38% |