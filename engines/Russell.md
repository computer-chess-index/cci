# Engine: Russell

Author: Dominic Fuentes

Home: https://github.com/stup1d1y-0bv10us/russell

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-11-05 | 1604<sub>(+188) | 1827<sub>(+104) | 1972<sub>(+148) |  |
| 1.9 | 2026-10-30 | 1416<sub>(+71) | 1723<sub>(+50) | 1824<sub>(+65) |  |
| 1.8 | 2026-10-23 | 1345<sub>(+27) | 1673<sub>(+8) | 1759<sub>(+3) |  |
| 1.7 | 2026-10-16 | 1318<sub>(-75) | 1665<sub>(-8) | 1756<sub>(-22) |  |
| 1.4 | 2026-10-06 | 1393 | 1673 | 1778 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-11-05 | 1551<sub>(+132) | 1901<sub>(+56) | 1974<sub>(+80) |  |
| 1.9 | 2026-10-30 | 1419<sub>(+28) | 1845<sub>(+168) | 1894<sub>(+12) |  |
| 1.8 | 2026-10-23 | 1391<sub>(+40) | 1677<sub>(-56) | 1882<sub>(+26) |  |
| 1.7 | 2026-10-16 | 1351<sub>(-84) | 1733<sub>(+93) | 1856<sub>(-34) |  |
| 1.4 | 2026-10-06 | 1435 | 1640 | 1890 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-10-06 | 1435 | 1640 | 1890 |  |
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

Generated: 2026-12-07 07:14:55

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.4", "1.7", "1.8", "1.9", "2.0"]
  y-axis "Elo Rating" 1300 --> 2000
  line "E1: STC (8.0+0.08s)" [1393, 1318, 1345, 1416, 1604]
  line "E1: LTC (60.0+0.60s)" [1673, 1665, 1673, 1723, 1827]
  line "E1: VLTC (2m24s+1.12s)" [1778, 1756, 1759, 1824, 1972]
  line "P1: STC (8.0+0.08s)" [1435, 1351, 1391, 1419, 1551]
  line "P1: LTC (60.0+0.60s)" [1640, 1733, 1677, 1845, 1901]
  line "P1: VLTC (2m24s+1.12s)" [1890, 1856, 1882, 1894, 1974]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1974 | 39 | 204 | 53% | 1943 | 38% |
|  |  | E1 | 1972 | 34 | 274 | 50% | 1975 | 33% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1901 | 41 | 184 | 51% | 1891 | 35% |
|  |  | E1 | 1827 | 31 | 316 | 51% | 1823 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1551 | 34 | 270 | 55% | 1508 | 40% |
|  |  | E1 | 1604 | 31 | 334 | 52% | 1589 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1824 | 36 | 256 | 50% | 1825 | 34% |
|  |  | P1 | 1894 | 46 | 152 | 55% | 1850 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1845 | 40 | 204 | 47% | 1881 | 33% |
|  |  | E1 | 1723 | 33 | 308 | 53% | 1704 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1419 | 41 | 202 | 55% | 1370 | 33% |
|  |  | E1 | 1416 | 34 | 276 | 49% | 1424 | 32% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.8 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1882 | 55 | 108 | 53% | 1855 | 31% |
|  |  | E1 | 1759 | 37 | 232 | 51% | 1774 | 36% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1677 | 48 | 148 | 51% | 1704 | 30% |
|  |  | E1 | 1673 | 38 | 224 | 49% | 1683 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1391 | 56 | 100 | 50% | 1389 | 32% |
|  |  | E1 | 1345 | 39 | 214 | 52% | 1328 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.7 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1856 | 53 | 120 | 43% | 1937 | 31% |
|  |  | E1 | 1756 | 39 | 214 | 49% | 1766 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1733 | 54 | 108 | 51% | 1723 | 31% |
|  |  | E1 | 1665 | 40 | 208 | 52% | 1654 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1351 | 50 | 140 | 50% | 1374 | 25% |
|  |  | E1 | 1318 | 40 | 204 | 53% | 1296 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1890 | 50 | 144 | 55% | 1829 | 26% |
|  |  | E1 | 1778 | 39 | 222 | 55% | 1727 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1640 | 59 | 120 | 69% | 1353 | 25% |
|  |  | E1 | 1673 | 41 | 210 | 57% | 1565 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1393 | 45 | 168 | 53% | 1374 | 30% |
|  |  | P1 | 1435 | 54 | 128 | 44% | 1551 | 27% |