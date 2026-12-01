# Engine: Russell

Author: Dominic Fuentes

Home: https://github.com/stup1d1y-0bv10us/russell

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-11-05 | 1647<sub>(+184) | 1882<sub>(+115) | 2018<sub>(+148) |  |
| 1.9 | 2026-10-30 | 1463<sub>(+75) | 1767<sub>(+48) | 1870<sub>(+66) |  |
| 1.8 | 2026-10-23 | 1388<sub>(+26) | 1719<sub>(+9) | 1804<sub>(+2) |  |
| 1.7 | 2026-10-16 | 1362<sub>(-74) | 1710<sub>(-7) | 1802<sub>(-22) |  |
| 1.4 | 2026-10-06 | 1436 | 1717 | 1824 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-11-05 | 1551<sub>(+129) | 1895<sub>(+48) | 1971<sub>(+80) |  |
| 1.9 | 2026-10-30 | 1422<sub>(+30) | 1847<sub>(+169) | 1891<sub>(+10) |  |
| 1.8 | 2026-10-23 | 1392<sub>(+39) | 1678<sub>(-54) | 1881<sub>(+27) |  |
| 1.7 | 2026-10-16 | 1353<sub>(-83) | 1732<sub>(+90) | 1854<sub>(-32) |  |
| 1.4 | 2026-10-06 | 1436 | 1642 | 1886 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-10-06 | 1436 | 1642 | 1886 |  |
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

Generated: 2026-12-01 05:43:05

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.4", "1.7", "1.8", "1.9", "2.0"]
  y-axis "Elo Rating" 1300 --> 2100
  line "E1: STC (8.0+0.08s)" [1436, 1362, 1388, 1463, 1647]
  line "E1: LTC (60.0+0.60s)" [1717, 1710, 1719, 1767, 1882]
  line "E1: VLTC (2m24s+1.12s)" [1824, 1802, 1804, 1870, 2018]
  line "P1: STC (8.0+0.08s)" [1436, 1353, 1392, 1422, 1551]
  line "P1: LTC (60.0+0.60s)" [1642, 1732, 1678, 1847, 1895]
  line "P1: VLTC (2m24s+1.12s)" [1886, 1854, 1881, 1891, 1971]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1971 | 39 | 204 | 53% | 1940 | 38% |
|  |  | E1 | 2018 | 36 | 254 | 49% | 2026 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1895 | 42 | 180 | 51% | 1889 | 36% |
|  |  | E1 | 1882 | 32 | 304 | 52% | 1868 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1551 | 35 | 246 | 55% | 1504 | 41% |
|  |  | E1 | 1647 | 32 | 326 | 51% | 1635 | 32% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1870 | 36 | 252 | 51% | 1870 | 34% |
|  |  | P1 | 1891 | 46 | 152 | 55% | 1848 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1767 | 33 | 304 | 52% | 1750 | 31% |
|  |  | P1 | 1847 | 40 | 200 | 48% | 1878 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1422 | 40 | 202 | 55% | 1373 | 33% |
|  |  | E1 | 1463 | 35 | 268 | 49% | 1469 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.8 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1881 | 55 | 108 | 53% | 1854 | 31% |
|  |  | E1 | 1804 | 37 | 232 | 51% | 1818 | 36% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1678 | 48 | 148 | 51% | 1705 | 30% |
|  |  | E1 | 1719 | 38 | 224 | 49% | 1729 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1392 | 56 | 100 | 50% | 1391 | 32% |
|  |  | E1 | 1388 | 39 | 214 | 52% | 1372 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.7 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1854 | 53 | 120 | 43% | 1935 | 31% |
|  |  | E1 | 1802 | 39 | 214 | 49% | 1812 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1732 | 54 | 108 | 51% | 1723 | 31% |
|  |  | E1 | 1710 | 40 | 208 | 52% | 1700 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1353 | 50 | 140 | 50% | 1376 | 25% |
|  |  | E1 | 1362 | 40 | 204 | 53% | 1339 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1886 | 50 | 144 | 55% | 1827 | 26% |
|  |  | E1 | 1824 | 39 | 222 | 55% | 1771 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1642 | 59 | 120 | 69% | 1354 | 25% |
|  |  | E1 | 1717 | 41 | 210 | 57% | 1608 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1436 | 54 | 128 | 44% | 1554 | 27% |
|  |  | E1 | 1436 | 45 | 168 | 53% | 1415 | 30% |