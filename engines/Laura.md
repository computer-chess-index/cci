# Engine: Laura

Author: Hans Tibberio

Home: https://github.com/HansTibberio/Laura

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 8.0.0 | 2026-11-22 | 2323<sub>(+176) | 2718<sub>(+249) | 2813<sub>(+149) |  |
| 7.0.0 | 2026-11-14 | 2147<sub>(-36) | 2469<sub>(+136) | 2664<sub>(+158) |  |
| 6.0.0 | 2026-11-12 | 2183<sub>(+177) | 2333<sub>(+62) | 2506<sub>(+164) |  |
| 5.0.0 | 2026-11-10 | 2006<sub>(+371) | 2271<sub>(+415) | 2342<sub>(+441) |  |
| 4.0.0 | 2026-05-09 | 1635 | 1856 | 1901 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 8.0.0 | 2026-11-22 | 2330<sub>(+166) | 2554<sub>(+29) | 2780<sub>(+156) |  |
| 7.0.0 | 2026-11-14 | 2164<sub>(+132) | 2525<sub>(+171) | 2624<sub>(+141) |  |
| 6.0.0 | 2026-11-12 | 2032<sub>(+34) | 2354<sub>(+151) | 2483<sub>(+251) |  |
| 5.0.0 | 2026-11-10 | 1998<sub>(+350) | 2203<sub>(+486) | 2232<sub>(+350) |  |
| 4.0.0 | 2026-05-09 | 1648 | 1717 | 1882 |  |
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

Generated: 2026-11-30 05:39:52

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.0.0", "5.0.0", "6.0.0", "7.0.0", "8.0.0"]
  y-axis "Elo Rating" 1600 --> 2900
  line "E1: STC (8.0+0.08s)" [1635, 2006, 2183, 2147, 2323]
  line "E1: LTC (60.0+0.60s)" [1856, 2271, 2333, 2469, 2718]
  line "E1: VLTC (2m24s+1.12s)" [1901, 2342, 2506, 2664, 2813]
  line "P1: STC (8.0+0.08s)" [1648, 1998, 2032, 2164, 2330]
  line "P1: LTC (60.0+0.60s)" [1717, 2203, 2354, 2525, 2554]
  line "P1: VLTC (2m24s+1.12s)" [1882, 2232, 2483, 2624, 2780]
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
| 8.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2813 | 54 | 116 | 55% | 2769 | 28% |
|  |  | P1 | 2780 | 80 | 52 | 53% | 2754 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2554 | 107 | 28 | 41% | 2638 | 32% |
|  |  | E1 | 2718 | 53 | 130 | 47% | 2745 | 20% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2330 | 68 | 78 | 48% | 2349 | 17% |
|  |  | E1 | 2323 | 70 | 68 | 53% | 2299 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 7.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2624 | 52 | 130 | 45% | 2674 | 22% |
|  |  | E1 | 2664 | 45 | 176 | 55% | 2612 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2525 | 55 | 110 | 49% | 2529 | 25% |
|  |  | E1 | 2469 | 47 | 158 | 53% | 2442 | 20% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2164 | 69 | 72 | 51% | 2159 | 24% |
|  |  | E1 | 2147 | 53 | 128 | 50% | 2137 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2506 | 62 | 92 | 51% | 2493 | 20% |
|  |  | P1 | 2483 | 64 | 86 | 53% | 2452 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2333 | 60 | 96 | 46% | 2372 | 24% |
|  |  | P1 | 2354 | 60 | 92 | 47% | 2381 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2183 | 65 | 82 | 54% | 2132 | 26% |
|  |  | P1 | 2032 | 94 | 40 | 50% | 2032 | 15% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2232 | 69 | 72 | 49% | 2236 | 24% |
|  |  | E1 | 2342 | 54 | 120 | 48% | 2358 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2203 | 77 | 68 | 61% | 2083 | 10% |
|  |  | E1 | 2271 | 55 | 122 | 54% | 2201 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1998 | 85 | 50 | 55% | 1943 | 18% |
|  |  | E1 | 2006 | 60 | 106 | 53% | 1948 | 17% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1990 | 39 | 238 | 50% | 1995 | 19% |
|  |  | P1 | 1882 | 59 | 116 | 41% | 2028 | 16% |
|  |  | E1 | 1901 | 46 | 192 | 42% | 2045 | 16% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1890 | 38 | 268 | 48% | 1910 | 13% |
|  |  | P1 | 1717 | 68 | 100 | 38% | 1922 | 12% |
|  |  | E1 | 1856 | 49 | 168 | 49% | 1905 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1648 | 72 | 92 | 39% | 1864 | 9% |
|  |  | E1 | 1635 | 50 | 170 | 48% | 1739 | 15% |
|  |  | T1 | 1731 | 37 | 280 | 51% | 1725 | 14% |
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