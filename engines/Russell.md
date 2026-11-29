# Engine: Russell

Author: Dominic Fuentes

Home: https://github.com/stup1d1y-0bv10us/russell

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-11-05 | 1644<sub>(+181) | 1877<sub>(+111) | 2017<sub>(+149) |  |
| 1.9 | 2026-10-30 | 1463<sub>(+75) | 1766<sub>(+49) | 1868<sub>(+66) |  |
| 1.8 | 2026-10-23 | 1388<sub>(+27) | 1717<sub>(+7) | 1802<sub>(+2) |  |
| 1.7 | 2026-10-16 | 1361<sub>(-75) | 1710<sub>(-9) | 1800<sub>(-23) |  |
| 1.4 | 2026-10-06 | 1436 | 1719 | 1823 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-11-05 | 1553<sub>(+130) | 1886<sub>(+42) | 1971<sub>(+80) |  |
| 1.9 | 2026-10-30 | 1423<sub>(+28) | 1844<sub>(+165) | 1891<sub>(+12) |  |
| 1.8 | 2026-10-23 | 1395<sub>(+38) | 1679<sub>(-56) | 1879<sub>(+27) |  |
| 1.7 | 2026-10-16 | 1357<sub>(-82) | 1735<sub>(+92) | 1852<sub>(-35) |  |
| 1.4 | 2026-10-06 | 1439 | 1643 | 1887 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-10-06 | 1439 | 1643 | 1887 |  |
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

Generated: 2026-11-29 05:42:40

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.4", "1.7", "1.8", "1.9", "2.0"]
  y-axis "Elo Rating" 1300 --> 2100
  line "E1: STC (8.0+0.08s)" [1436, 1361, 1388, 1463, 1644]
  line "E1: LTC (60.0+0.60s)" [1719, 1710, 1717, 1766, 1877]
  line "E1: VLTC (2m24s+1.12s)" [1823, 1800, 1802, 1868, 2017]
  line "P1: STC (8.0+0.08s)" [1439, 1357, 1395, 1423, 1553]
  line "P1: LTC (60.0+0.60s)" [1643, 1735, 1679, 1844, 1886]
  line "P1: VLTC (2m24s+1.12s)" [1887, 1852, 1879, 1891, 1971]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1971 | 39 | 204 | 53% | 1940 | 38% |
|  |  | E1 | 2017 | 36 | 254 | 49% | 2025 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1886 | 43 | 172 | 50% | 1889 | 35% |
|  |  | E1 | 1877 | 32 | 300 | 52% | 1867 | 41% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1553 | 36 | 238 | 55% | 1503 | 41% |
|  |  | E1 | 1644 | 32 | 318 | 51% | 1635 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1891 | 46 | 152 | 55% | 1847 | 32% |
|  |  | E1 | 1868 | 36 | 252 | 51% | 1870 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1844 | 41 | 196 | 47% | 1879 | 33% |
|  |  | E1 | 1766 | 33 | 304 | 52% | 1748 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1423 | 41 | 202 | 55% | 1374 | 33% |
|  |  | E1 | 1463 | 35 | 268 | 49% | 1470 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.8 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1879 | 55 | 108 | 53% | 1852 | 31% |
|  |  | E1 | 1802 | 37 | 232 | 51% | 1818 | 36% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1679 | 48 | 148 | 51% | 1706 | 30% |
|  |  | E1 | 1717 | 38 | 224 | 49% | 1728 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1388 | 39 | 214 | 52% | 1372 | 31% |
|  |  | P1 | 1395 | 56 | 100 | 50% | 1393 | 32% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.7 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1852 | 53 | 120 | 43% | 1935 | 31% |
|  |  | E1 | 1800 | 39 | 214 | 49% | 1809 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1735 | 54 | 108 | 51% | 1725 | 31% |
|  |  | E1 | 1710 | 40 | 208 | 52% | 1700 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1357 | 50 | 140 | 50% | 1380 | 25% |
|  |  | E1 | 1361 | 40 | 204 | 53% | 1339 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1823 | 39 | 222 | 55% | 1770 | 32% |
|  |  | P1 | 1887 | 50 | 144 | 55% | 1827 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1719 | 41 | 210 | 57% | 1608 | 31% |
|  |  | P1 | 1643 | 59 | 120 | 69% | 1354 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1436 | 45 | 168 | 53% | 1415 | 30% |
|  |  | P1 | 1439 | 54 | 128 | 44% | 1555 | 27% |