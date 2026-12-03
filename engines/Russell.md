# Engine: Russell

Author: Dominic Fuentes

Home: https://github.com/stup1d1y-0bv10us/russell

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-11-05 | 1647<sub>(+184) | 1875<sub>(+108) | 2020<sub>(+152) |  |
| 1.9 | 2026-10-30 | 1463<sub>(+75) | 1767<sub>(+48) | 1868<sub>(+63) |  |
| 1.8 | 2026-10-23 | 1388<sub>(+27) | 1719<sub>(+10) | 1805<sub>(+3) |  |
| 1.7 | 2026-10-16 | 1361<sub>(-74) | 1709<sub>(-8) | 1802<sub>(-22) |  |
| 1.4 | 2026-10-06 | 1435 | 1717 | 1824 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-11-05 | 1551<sub>(+129) | 1899<sub>(+54) | 1971<sub>(+78) |  |
| 1.9 | 2026-10-30 | 1422<sub>(+29) | 1845<sub>(+170) | 1893<sub>(+12) |  |
| 1.8 | 2026-10-23 | 1393<sub>(+39) | 1675<sub>(-57) | 1881<sub>(+27) |  |
| 1.7 | 2026-10-16 | 1354<sub>(-82) | 1732<sub>(+90) | 1854<sub>(-33) |  |
| 1.4 | 2026-10-06 | 1436 | 1642 | 1887 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-10-06 | 1436 | 1642 | 1887 |  |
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

Generated: 2026-12-03 05:43:49

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.4", "1.7", "1.8", "1.9", "2.0"]
  y-axis "Elo Rating" 1300 --> 2100
  line "E1: STC (8.0+0.08s)" [1435, 1361, 1388, 1463, 1647]
  line "E1: LTC (60.0+0.60s)" [1717, 1709, 1719, 1767, 1875]
  line "E1: VLTC (2m24s+1.12s)" [1824, 1802, 1805, 1868, 2020]
  line "P1: STC (8.0+0.08s)" [1436, 1354, 1393, 1422, 1551]
  line "P1: LTC (60.0+0.60s)" [1642, 1732, 1675, 1845, 1899]
  line "P1: VLTC (2m24s+1.12s)" [1887, 1854, 1881, 1893, 1971]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1971 | 39 | 204 | 53% | 1940 | 38% |
|  |  | E1 | 2020 | 35 | 266 | 50% | 2024 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1899 | 41 | 184 | 51% | 1890 | 35% |
|  |  | E1 | 1875 | 31 | 312 | 51% | 1868 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1551 | 35 | 246 | 55% | 1503 | 41% |
|  |  | E1 | 1647 | 32 | 326 | 51% | 1634 | 32% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1868 | 36 | 256 | 50% | 1871 | 34% |
|  |  | P1 | 1893 | 46 | 152 | 55% | 1848 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1767 | 33 | 304 | 52% | 1750 | 31% |
|  |  | P1 | 1845 | 40 | 200 | 48% | 1878 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1463 | 35 | 272 | 49% | 1469 | 31% |
|  |  | P1 | 1422 | 41 | 202 | 55% | 1373 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.8 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1881 | 55 | 108 | 53% | 1854 | 31% |
|  |  | E1 | 1805 | 37 | 232 | 51% | 1820 | 36% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1675 | 48 | 148 | 51% | 1702 | 30% |
|  |  | E1 | 1719 | 38 | 224 | 49% | 1729 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1393 | 56 | 100 | 50% | 1392 | 32% |
|  |  | E1 | 1388 | 39 | 214 | 52% | 1372 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.7 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1854 | 53 | 120 | 43% | 1935 | 31% |
|  |  | E1 | 1802 | 39 | 214 | 49% | 1812 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1732 | 54 | 108 | 51% | 1721 | 31% |
|  |  | E1 | 1709 | 40 | 208 | 52% | 1698 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1354 | 50 | 140 | 50% | 1377 | 25% |
|  |  | E1 | 1361 | 40 | 204 | 53% | 1339 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1887 | 50 | 144 | 55% | 1827 | 26% |
|  |  | E1 | 1824 | 39 | 222 | 55% | 1771 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1642 | 59 | 120 | 69% | 1353 | 25% |
|  |  | E1 | 1717 | 41 | 210 | 57% | 1607 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1436 | 54 | 128 | 44% | 1553 | 27% |
|  |  | E1 | 1435 | 45 | 168 | 53% | 1415 | 30% |