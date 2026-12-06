# Engine: Russell

Author: Dominic Fuentes

Home: https://github.com/stup1d1y-0bv10us/russell

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-11-05 | 1602<sub>(+186) | 1827<sub>(+107) | 1971<sub>(+150) |  |
| 1.9 | 2026-10-30 | 1416<sub>(+74) | 1720<sub>(+49) | 1821<sub>(+63) |  |
| 1.8 | 2026-10-23 | 1342<sub>(+27) | 1671<sub>(+9) | 1758<sub>(+3) |  |
| 1.7 | 2026-10-16 | 1315<sub>(-76) | 1662<sub>(-8) | 1755<sub>(-22) |  |
| 1.4 | 2026-10-06 | 1391 | 1670 | 1777 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-11-05 | 1546<sub>(+131) | 1895<sub>(+52) | 1967<sub>(+78) |  |
| 1.9 | 2026-10-30 | 1415<sub>(+30) | 1843<sub>(+172) | 1889<sub>(+12) |  |
| 1.8 | 2026-10-23 | 1385<sub>(+39) | 1671<sub>(-57) | 1877<sub>(+27) |  |
| 1.7 | 2026-10-16 | 1346<sub>(-84) | 1728<sub>(+92) | 1850<sub>(-35) |  |
| 1.4 | 2026-10-06 | 1430 | 1636 | 1885 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-10-06 | 1430 | 1636 | 1885 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Russell+<version>&body=###%20Engine%20name%0ARussell%0A%0A###%20Version%0A2.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 09:49:31

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.4", "1.7", "1.8", "1.9", "2.0"]
  y-axis "Elo Rating" 1300 --> 2000
  line "E1: STC (8.0+0.08s)" [1391, 1315, 1342, 1416, 1602]
  line "E1: LTC (60.0+0.60s)" [1670, 1662, 1671, 1720, 1827]
  line "E1: VLTC (2m24s+1.12s)" [1777, 1755, 1758, 1821, 1971]
  line "P1: STC (8.0+0.08s)" [1430, 1346, 1385, 1415, 1546]
  line "P1: LTC (60.0+0.60s)" [1636, 1728, 1671, 1843, 1895]
  line "P1: VLTC (2m24s+1.12s)" [1885, 1850, 1877, 1889, 1967]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1967 | 39 | 204 | 53% | 1936 | 38% |
|  |  | E1 | 1971 | 35 | 266 | 50% | 1975 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1895 | 41 | 184 | 51% | 1886 | 35% |
|  |  | E1 | 1827 | 31 | 312 | 51% | 1821 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1602 | 32 | 330 | 52% | 1585 | 32% |
|  |  | P1 | 1546 | 34 | 266 | 55% | 1501 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1889 | 46 | 152 | 55% | 1844 | 32% |
|  |  | E1 | 1821 | 36 | 256 | 50% | 1824 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1843 | 40 | 200 | 48% | 1875 | 33% |
|  |  | E1 | 1720 | 33 | 304 | 52% | 1701 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1415 | 41 | 202 | 55% | 1366 | 33% |
|  |  | E1 | 1416 | 35 | 272 | 49% | 1422 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.8 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1758 | 37 | 232 | 51% | 1773 | 36% |
|  |  | P1 | 1877 | 55 | 108 | 53% | 1850 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1671 | 48 | 148 | 51% | 1698 | 30% |
|  |  | E1 | 1671 | 38 | 224 | 49% | 1682 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1385 | 56 | 100 | 50% | 1384 | 32% |
|  |  | E1 | 1342 | 39 | 214 | 52% | 1326 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.7 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1850 | 53 | 120 | 43% | 1932 | 31% |
|  |  | E1 | 1755 | 39 | 214 | 49% | 1764 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1728 | 54 | 108 | 51% | 1717 | 31% |
|  |  | E1 | 1662 | 40 | 208 | 52% | 1651 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1346 | 50 | 140 | 50% | 1369 | 25% |
|  |  | E1 | 1315 | 40 | 204 | 53% | 1292 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1885 | 50 | 144 | 55% | 1824 | 26% |
|  |  | E1 | 1777 | 39 | 222 | 55% | 1724 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1636 | 59 | 120 | 69% | 1349 | 25% |
|  |  | E1 | 1670 | 41 | 210 | 57% | 1562 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1430 | 54 | 128 | 44% | 1547 | 27% |
|  |  | E1 | 1391 | 45 | 168 | 53% | 1370 | 30% |