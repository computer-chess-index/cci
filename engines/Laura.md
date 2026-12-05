# Engine: Laura

Author: Hans Tibberio

Home: https://github.com/HansTibberio/Laura

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 8.0.0 | 2026-11-22 | 2276<sub>(+175) | 2666<sub>(+248) | 2754<sub>(+139) |  |
| 7.0.0 | 2026-11-14 | 2101<sub>(-35) | 2418<sub>(+132) | 2615<sub>(+155) |  |
| 6.0.0 | 2026-11-12 | 2136<sub>(+176) | 2286<sub>(+63) | 2460<sub>(+165) |  |
| 5.0.0 | 2026-11-10 | 1960<sub>(+370) | 2223<sub>(+411) | 2295<sub>(+439) |  |
| 4.0.0 | 2026-05-09 | 1590 | 1812 | 1856 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 8.0.0 | 2026-11-22 | 2325<sub>(+168) | 2592<sub>(+65) | 2781<sub>(+151) |  |
| 7.0.0 | 2026-11-14 | 2157<sub>(+124) | 2527<sub>(+171) | 2630<sub>(+143) |  |
| 6.0.0 | 2026-11-12 | 2033<sub>(+34) | 2356<sub>(+153) | 2487<sub>(+253) |  |
| 5.0.0 | 2026-11-10 | 1999<sub>(+351) | 2203<sub>(+486) | 2234<sub>(+348) |  |
| 4.0.0 | 2026-05-09 | 1648 | 1717 | 1886 |  |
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

Generated: 2026-12-05 05:40:02

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.0.0", "5.0.0", "6.0.0", "7.0.0", "8.0.0"]
  y-axis "Elo Rating" 1500 --> 2800
  line "E1: STC (8.0+0.08s)" [1590, 1960, 2136, 2101, 2276]
  line "E1: LTC (60.0+0.60s)" [1812, 2223, 2286, 2418, 2666]
  line "E1: VLTC (2m24s+1.12s)" [1856, 2295, 2460, 2615, 2754]
  line "P1: STC (8.0+0.08s)" [1648, 1999, 2033, 2157, 2325]
  line "P1: LTC (60.0+0.60s)" [1717, 2203, 2356, 2527, 2592]
  line "P1: VLTC (2m24s+1.12s)" [1886, 2234, 2487, 2630, 2781]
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
| 8.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2781 | 80 | 52 | 53% | 2755 | 25% |
|  |  | E1 | 2754 | 48 | 144 | 53% | 2724 | 27% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2592 | 53 | 118 | 47% | 2623 | 29% |
|  |  | E1 | 2666 | 49 | 152 | 46% | 2703 | 20% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2325 | 61 | 94 | 48% | 2346 | 19% |
|  |  | E1 | 2276 | 65 | 80 | 52% | 2260 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2615 | 45 | 176 | 55% | 2565 | 20% |
|  |  | P1 | 2630 | 51 | 134 | 46% | 2674 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2418 | 47 | 162 | 52% | 2398 | 21% |
|  |  | P1 | 2527 | 55 | 110 | 49% | 2531 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2157 | 63 | 84 | 50% | 2157 | 24% |
|  |  | E1 | 2101 | 53 | 128 | 50% | 2091 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2487 | 64 | 86 | 53% | 2456 | 21% |
|  |  | E1 | 2460 | 62 | 92 | 51% | 2446 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2356 | 60 | 92 | 47% | 2384 | 27% |
|  |  | E1 | 2286 | 60 | 96 | 46% | 2325 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2033 | 94 | 40 | 50% | 2034 | 15% |
|  |  | E1 | 2136 | 65 | 82 | 54% | 2084 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2234 | 69 | 72 | 49% | 2240 | 24% |
|  |  | E1 | 2295 | 54 | 120 | 48% | 2311 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2223 | 55 | 122 | 54% | 2157 | 23% |
|  |  | P1 | 2203 | 77 | 68 | 61% | 2083 | 10% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1960 | 60 | 106 | 53% | 1902 | 17% |
|  |  | P1 | 1999 | 85 | 50 | 55% | 1945 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1990 | 39 | 238 | 50% | 1995 | 19% |
|  |  | P1 | 1886 | 59 | 116 | 41% | 2030 | 16% |
|  |  | E1 | 1856 | 46 | 192 | 42% | 2001 | 16% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1890 | 38 | 268 | 48% | 1910 | 13% |
|  |  | P1 | 1717 | 68 | 100 | 38% | 1924 | 12% |
|  |  | E1 | 1812 | 49 | 168 | 49% | 1860 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1731 | 37 | 280 | 51% | 1725 | 14% |
|  |  | P1 | 1648 | 72 | 92 | 39% | 1864 | 9% |
|  |  | E1 | 1590 | 50 | 170 | 48% | 1696 | 15% |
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