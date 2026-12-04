# Engine: Laura

Author: Hans Tibberio

Home: https://github.com/HansTibberio/Laura

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 8.0.0 | 2026-11-22 | 2333<sub>(+186) | 2704<sub>(+242) | 2800<sub>(+139) |  |
| 7.0.0 | 2026-11-14 | 2147<sub>(-35) | 2462<sub>(+131) | 2661<sub>(+157) |  |
| 6.0.0 | 2026-11-12 | 2182<sub>(+177) | 2331<sub>(+62) | 2504<sub>(+164) |  |
| 5.0.0 | 2026-11-10 | 2005<sub>(+369) | 2269<sub>(+411) | 2340<sub>(+439) |  |
| 4.0.0 | 2026-05-09 | 1636 | 1858 | 1901 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 8.0.0 | 2026-11-22 | 2321<sub>(+166) | 2596<sub>(+71) | 2778<sub>(+151) |  |
| 7.0.0 | 2026-11-14 | 2155<sub>(+125) | 2525<sub>(+172) | 2627<sub>(+143) |  |
| 6.0.0 | 2026-11-12 | 2030<sub>(+33) | 2353<sub>(+152) | 2484<sub>(+252) |  |
| 5.0.0 | 2026-11-10 | 1997<sub>(+351) | 2201<sub>(+486) | 2232<sub>(+350) |  |
| 4.0.0 | 2026-05-09 | 1646 | 1715 | 1882 |  |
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

Generated: 2026-12-04 05:40:02

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.0.0", "5.0.0", "6.0.0", "7.0.0", "8.0.0"]
  y-axis "Elo Rating" 1600 --> 2800
  line "E1: STC (8.0+0.08s)" [1636, 2005, 2182, 2147, 2333]
  line "E1: LTC (60.0+0.60s)" [1858, 2269, 2331, 2462, 2704]
  line "E1: VLTC (2m24s+1.12s)" [1901, 2340, 2504, 2661, 2800]
  line "P1: STC (8.0+0.08s)" [1646, 1997, 2030, 2155, 2321]
  line "P1: LTC (60.0+0.60s)" [1715, 2201, 2353, 2525, 2596]
  line "P1: VLTC (2m24s+1.12s)" [1882, 2232, 2484, 2627, 2778]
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
| 8.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2800 | 48 | 144 | 53% | 2770 | 27% |
|  |  | P1 | 2778 | 80 | 52 | 53% | 2753 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2704 | 50 | 148 | 46% | 2749 | 21% |
|  |  | P1 | 2596 | 54 | 114 | 47% | 2620 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2321 | 61 | 94 | 48% | 2344 | 19% |
|  |  | E1 | 2333 | 68 | 72 | 53% | 2302 | 29% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2627 | 51 | 134 | 46% | 2672 | 22% |
|  |  | E1 | 2661 | 45 | 176 | 55% | 2611 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2525 | 55 | 110 | 49% | 2530 | 25% |
|  |  | E1 | 2462 | 47 | 162 | 52% | 2442 | 21% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2155 | 63 | 84 | 50% | 2155 | 24% |
|  |  | E1 | 2147 | 53 | 128 | 50% | 2137 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2484 | 64 | 86 | 53% | 2452 | 21% |
|  |  | E1 | 2504 | 62 | 92 | 51% | 2492 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2331 | 60 | 96 | 46% | 2371 | 24% |
|  |  | P1 | 2353 | 60 | 92 | 47% | 2381 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2182 | 65 | 82 | 54% | 2130 | 26% |
|  |  | P1 | 2030 | 94 | 40 | 50% | 2030 | 15% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2232 | 69 | 72 | 49% | 2236 | 24% |
|  |  | E1 | 2340 | 54 | 120 | 48% | 2357 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2201 | 77 | 68 | 61% | 2079 | 10% |
|  |  | E1 | 2269 | 55 | 122 | 54% | 2199 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1997 | 85 | 50 | 55% | 1943 | 18% |
|  |  | E1 | 2005 | 60 | 106 | 53% | 1947 | 17% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1990 | 39 | 238 | 50% | 1995 | 19% |
|  |  | P1 | 1882 | 59 | 116 | 41% | 2026 | 16% |
|  |  | E1 | 1901 | 46 | 192 | 42% | 2045 | 16% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1890 | 38 | 268 | 48% | 1910 | 13% |
|  |  | P1 | 1715 | 68 | 100 | 38% | 1920 | 12% |
|  |  | E1 | 1858 | 49 | 168 | 49% | 1906 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1731 | 37 | 280 | 51% | 1725 | 14% |
|  |  | P1 | 1646 | 72 | 92 | 39% | 1862 | 9% |
|  |  | E1 | 1636 | 50 | 170 | 48% | 1742 | 15% |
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