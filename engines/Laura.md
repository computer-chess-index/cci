# Engine: Laura

Author: Hans Tibberio

Home: https://github.com/HansTibberio/Laura

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 8.0.0 | 2026-11-22 | 2244<sub>(+146) | 2660<sub>(+245) | 2753<sub>(+141) |  |
| 7.0.0 | 2026-11-14 | 2098<sub>(-35) | 2415<sub>(+131) | 2612<sub>(+155) |  |
| 6.0.0 | 2026-11-12 | 2133<sub>(+175) | 2284<sub>(+62) | 2457<sub>(+163) |  |
| 5.0.0 | 2026-11-10 | 1958<sub>(+370) | 2222<sub>(+413) | 2294<sub>(+440) |  |
| 4.0.0 | 2026-05-09 | 1588 | 1809 | 1854 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 8.0.0 | 2026-11-22 | 2331<sub>(+179) | 2585<sub>(+65) | 2776<sub>(+153) |  |
| 7.0.0 | 2026-11-14 | 2152<sub>(+124) | 2520<sub>(+170) | 2623<sub>(+142) |  |
| 6.0.0 | 2026-11-12 | 2028<sub>(+31) | 2350<sub>(+154) | 2481<sub>(+253) |  |
| 5.0.0 | 2026-11-10 | 1997<sub>(+355) | 2196<sub>(+484) | 2228<sub>(+349) |  |
| 4.0.0 | 2026-05-09 | 1642 | 1712 | 1879 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.0.0 | 2026-05-09 | 1731<sub>(+154) | 1890<sub>(+186) | 1990<sub>(+173) |  |
| 3.0.0 | 2026-04-29 | 1577<sub>(+213) | 1704<sub>(+33) | 1817<sub>(+121) |  |
| 2.0.0 | 2026-04-23 | 1364<sub>(+61) | 1671<sub>(+187) | 1696<sub>(+283) |  |
| 1.1.0 | 2026-01-26 | 1303 | 1484 | 1413 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Laura+<version>&body=###%20Engine%20name%0ALaura%0A%0A###%20Version%0A4.0.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 09:14:22

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.0.0", "5.0.0", "6.0.0", "7.0.0", "8.0.0"]
  y-axis "Elo Rating" 1500 --> 2800
  line "E1: STC (8.0+0.08s)" [1588, 1958, 2133, 2098, 2244]
  line "E1: LTC (60.0+0.60s)" [1809, 2222, 2284, 2415, 2660]
  line "E1: VLTC (2m24s+1.12s)" [1854, 2294, 2457, 2612, 2753]
  line "P1: STC (8.0+0.08s)" [1642, 1997, 2028, 2152, 2331]
  line "P1: LTC (60.0+0.60s)" [1712, 2196, 2350, 2520, 2585]
  line "P1: VLTC (2m24s+1.12s)" [1879, 2228, 2481, 2623, 2776]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.1.0", "2.0.0", "3.0.0", "4.0.0"]
  y-axis "Elo Rating" 1300 --> 2000
  line "T1: STC (8.0+0.08s)" [1303, 1364, 1577, 1731]
  line "T1: LTC (60.0+0.60s)" [1484, 1671, 1704, 1890]
  line "T1: VLTC (2m24s+1.12s)" [1413, 1696, 1817, 1990]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 8.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2776 | 80 | 52 | 53% | 2750 | 25% |
|  |  | E1 | 2753 | 48 | 144 | 53% | 2723 | 27% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2585 | 53 | 118 | 47% | 2616 | 29% |
|  |  | E1 | 2660 | 44 | 180 | 46% | 2696 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2331 | 60 | 98 | 49% | 2337 | 19% |
|  |  | E1 | 2244 | 51 | 132 | 50% | 2248 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2623 | 51 | 134 | 46% | 2668 | 22% |
|  |  | E1 | 2612 | 45 | 176 | 55% | 2562 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2520 | 55 | 110 | 49% | 2526 | 25% |
|  |  | E1 | 2415 | 47 | 162 | 52% | 2396 | 21% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2098 | 53 | 128 | 50% | 2088 | 18% |
|  |  | P1 | 2152 | 63 | 84 | 50% | 2152 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2481 | 64 | 86 | 53% | 2449 | 21% |
|  |  | E1 | 2457 | 62 | 92 | 51% | 2445 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2350 | 60 | 92 | 47% | 2379 | 27% |
|  |  | E1 | 2284 | 60 | 96 | 46% | 2323 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2028 | 94 | 40 | 50% | 2028 | 15% |
|  |  | E1 | 2133 | 65 | 82 | 54% | 2082 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2228 | 69 | 72 | 49% | 2233 | 24% |
|  |  | E1 | 2294 | 54 | 120 | 48% | 2310 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2196 | 77 | 68 | 61% | 2076 | 10% |
|  |  | E1 | 2222 | 55 | 122 | 54% | 2153 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1997 | 85 | 50 | 55% | 1941 | 18% |
|  |  | E1 | 1958 | 60 | 106 | 53% | 1899 | 17% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1854 | 46 | 192 | 42% | 1998 | 16% |
|  |  | T1 | 1990 | 39 | 238 | 50% | 1995 | 19% |
|  |  | P1 | 1879 | 59 | 116 | 41% | 2024 | 16% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1809 | 49 | 168 | 49% | 1858 | 15% |
|  |  | T1 | 1890 | 38 | 268 | 48% | 1910 | 13% |
|  |  | P1 | 1712 | 68 | 100 | 38% | 1917 | 12% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1588 | 50 | 170 | 48% | 1693 | 15% |
|  |  | T1 | 1731 | 37 | 280 | 51% | 1725 | 14% |
|  |  | P1 | 1642 | 72 | 92 | 39% | 1858 | 9% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1817 | 51 | 152 | 50% | 1797 | 13% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1704 | 53 | 136 | 50% | 1712 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1577 | 54 | 126 | 49% | 1585 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1696 | 56 | 98 | 53% | 1675 | 45% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1671 | 55 | 104 | 48% | 1698 | 39% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1364 | 56 | 108 | 55% | 1293 | 37% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1413 | 52 | 132 | 43% | 1589 | 37% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1484 | 51 | 134 | 43% | 1611 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1303 | 62 | 134 | 47% | 1347 | 25% |