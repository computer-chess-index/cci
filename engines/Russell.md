# Engine: Russell

Author: Dominic Fuentes

Home: https://github.com/stup1d1y-0bv10us/russell

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-11-05 | 1648<sub>(+185) | 1875<sub>(+106) | 2020<sub>(+150) |  |
| 1.9 | 2026-10-30 | 1463<sub>(+75) | 1769<sub>(+49) | 1870<sub>(+64) |  |
| 1.8 | 2026-10-23 | 1388<sub>(+27) | 1720<sub>(+10) | 1806<sub>(+2) |  |
| 1.7 | 2026-10-16 | 1361<sub>(-75) | 1710<sub>(-9) | 1804<sub>(-21) |  |
| 1.4 | 2026-10-06 | 1436 | 1719 | 1825 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-11-05 | 1548<sub>(+128) | 1899<sub>(+52) | 1972<sub>(+79) |  |
| 1.9 | 2026-10-30 | 1420<sub>(+28) | 1847<sub>(+172) | 1893<sub>(+14) |  |
| 1.8 | 2026-10-23 | 1392<sub>(+41) | 1675<sub>(-57) | 1879<sub>(+25) |  |
| 1.7 | 2026-10-16 | 1351<sub>(-84) | 1732<sub>(+92) | 1854<sub>(-33) |  |
| 1.4 | 2026-10-06 | 1435 | 1640 | 1887 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-10-06 | 1435 | 1640 | 1887 |  |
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

Generated: 2026-12-04 05:43:14

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.4", "1.7", "1.8", "1.9", "2.0"]
  y-axis "Elo Rating" 1300 --> 2100
  line "E1: STC (8.0+0.08s)" [1436, 1361, 1388, 1463, 1648]
  line "E1: LTC (60.0+0.60s)" [1719, 1710, 1720, 1769, 1875]
  line "E1: VLTC (2m24s+1.12s)" [1825, 1804, 1806, 1870, 2020]
  line "P1: STC (8.0+0.08s)" [1435, 1351, 1392, 1420, 1548]
  line "P1: LTC (60.0+0.60s)" [1640, 1732, 1675, 1847, 1899]
  line "P1: VLTC (2m24s+1.12s)" [1887, 1854, 1879, 1893, 1972]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1972 | 39 | 204 | 53% | 1941 | 38% |
|  |  | E1 | 2020 | 35 | 266 | 50% | 2024 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1899 | 41 | 184 | 51% | 1890 | 35% |
|  |  | E1 | 1875 | 31 | 312 | 51% | 1870 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1548 | 35 | 250 | 55% | 1503 | 41% |
|  |  | E1 | 1648 | 32 | 326 | 51% | 1635 | 32% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1893 | 46 | 152 | 55% | 1848 | 32% |
|  |  | E1 | 1870 | 36 | 256 | 50% | 1872 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1769 | 33 | 304 | 52% | 1751 | 31% |
|  |  | P1 | 1847 | 40 | 200 | 48% | 1879 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1463 | 35 | 272 | 49% | 1469 | 31% |
|  |  | P1 | 1420 | 40 | 202 | 55% | 1372 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.8 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1879 | 55 | 108 | 53% | 1854 | 31% |
|  |  | E1 | 1806 | 37 | 232 | 51% | 1821 | 36% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1675 | 48 | 148 | 51% | 1702 | 30% |
|  |  | E1 | 1720 | 38 | 224 | 49% | 1731 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1392 | 56 | 100 | 50% | 1391 | 32% |
|  |  | E1 | 1388 | 39 | 214 | 52% | 1372 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.7 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1854 | 53 | 120 | 43% | 1936 | 31% |
|  |  | E1 | 1804 | 39 | 214 | 49% | 1813 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1732 | 54 | 108 | 51% | 1721 | 31% |
|  |  | E1 | 1710 | 40 | 208 | 52% | 1700 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1351 | 50 | 140 | 50% | 1374 | 25% |
|  |  | E1 | 1361 | 40 | 204 | 53% | 1339 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1887 | 50 | 144 | 55% | 1828 | 26% |
|  |  | E1 | 1825 | 39 | 222 | 55% | 1773 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1640 | 59 | 120 | 69% | 1351 | 25% |
|  |  | E1 | 1719 | 41 | 210 | 57% | 1608 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1435 | 54 | 128 | 44% | 1553 | 27% |
|  |  | E1 | 1436 | 45 | 168 | 53% | 1415 | 30% |