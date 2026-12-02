# Engine: Russell

Author: Dominic Fuentes

Home: https://github.com/stup1d1y-0bv10us/russell

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-11-05 | 1646<sub>(+184) | 1881<sub>(+115) | 2020<sub>(+153) |  |
| 1.9 | 2026-10-30 | 1462<sub>(+76) | 1766<sub>(+49) | 1867<sub>(+63) |  |
| 1.8 | 2026-10-23 | 1386<sub>(+25) | 1717<sub>(+8) | 1804<sub>(+3) |  |
| 1.7 | 2026-10-16 | 1361<sub>(-74) | 1709<sub>(-8) | 1801<sub>(-22) |  |
| 1.4 | 2026-10-06 | 1435 | 1717 | 1823 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-11-05 | 1548<sub>(+130) | 1893<sub>(+52) | 1968<sub>(+81) |  |
| 1.9 | 2026-10-30 | 1418<sub>(+29) | 1841<sub>(+167) | 1887<sub>(+12) |  |
| 1.8 | 2026-10-23 | 1389<sub>(+39) | 1674<sub>(-54) | 1875<sub>(+25) |  |
| 1.7 | 2026-10-16 | 1350<sub>(-82) | 1728<sub>(+89) | 1850<sub>(-33) |  |
| 1.4 | 2026-10-06 | 1432 | 1639 | 1883 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-10-06 | 1432 | 1639 | 1883 |  |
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

Generated: 2026-12-02 05:43:08

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.4", "1.7", "1.8", "1.9", "2.0"]
  y-axis "Elo Rating" 1300 --> 2100
  line "E1: STC (8.0+0.08s)" [1435, 1361, 1386, 1462, 1646]
  line "E1: LTC (60.0+0.60s)" [1717, 1709, 1717, 1766, 1881]
  line "E1: VLTC (2m24s+1.12s)" [1823, 1801, 1804, 1867, 2020]
  line "P1: STC (8.0+0.08s)" [1432, 1350, 1389, 1418, 1548]
  line "P1: LTC (60.0+0.60s)" [1639, 1728, 1674, 1841, 1893]
  line "P1: VLTC (2m24s+1.12s)" [1883, 1850, 1875, 1887, 1968]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1968 | 39 | 204 | 53% | 1936 | 38% |
|  |  | E1 | 2020 | 35 | 266 | 50% | 2024 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1893 | 42 | 180 | 51% | 1885 | 36% |
|  |  | E1 | 1881 | 32 | 304 | 52% | 1867 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1548 | 35 | 246 | 55% | 1500 | 41% |
|  |  | E1 | 1646 | 32 | 326 | 51% | 1634 | 32% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1867 | 36 | 256 | 50% | 1870 | 34% |
|  |  | P1 | 1887 | 46 | 152 | 55% | 1843 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1841 | 40 | 200 | 48% | 1874 | 33% |
|  |  | E1 | 1766 | 33 | 304 | 52% | 1748 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1418 | 40 | 202 | 55% | 1370 | 33% |
|  |  | E1 | 1462 | 35 | 268 | 49% | 1467 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.8 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1875 | 55 | 108 | 53% | 1850 | 31% |
|  |  | E1 | 1804 | 37 | 232 | 51% | 1818 | 36% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1674 | 48 | 148 | 51% | 1702 | 30% |
|  |  | E1 | 1717 | 38 | 224 | 49% | 1728 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1389 | 56 | 100 | 50% | 1388 | 32% |
|  |  | E1 | 1386 | 39 | 214 | 52% | 1370 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.7 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1850 | 53 | 120 | 43% | 1931 | 31% |
|  |  | E1 | 1801 | 39 | 214 | 49% | 1810 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1728 | 54 | 108 | 51% | 1719 | 31% |
|  |  | E1 | 1709 | 40 | 208 | 52% | 1698 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1350 | 50 | 140 | 50% | 1373 | 25% |
|  |  | E1 | 1361 | 40 | 204 | 53% | 1338 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1883 | 50 | 144 | 55% | 1823 | 26% |
|  |  | E1 | 1823 | 39 | 222 | 55% | 1770 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1639 | 59 | 120 | 69% | 1351 | 25% |
|  |  | E1 | 1717 | 41 | 210 | 57% | 1607 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1435 | 45 | 168 | 53% | 1413 | 30% |
|  |  | P1 | 1432 | 54 | 128 | 44% | 1550 | 27% |