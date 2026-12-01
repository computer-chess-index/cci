# Engine: Zeppelin

Author: Jakub Szczerbinski

Home: https://github.com/jszczerbinsky/zeppelin

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-03-27 | 1774<sub>(+151) | 1980<sub>(-27) | 2176<sub>(+301) |  |
| 1.4.2 | 2026-03-22 | 1623 | 2007 | 1875 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-03-27 | 1897<sub>(+164) | 2044<sub>(+80) | 2142<sub>(+197) |  |
| 1.4.2 | 2026-03-22 | 1733 | 1964 | 1945 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-03-27 | 1913<sub>(+113) | 2188<sub>(+120) | 2263<sub>(+42) |  |
| 1.4.2 | 2026-03-22 | 1800<sub>(+13) | 2068<sub>(-62) | 2221<sub>(+41) |  |
| 1.4.1 | 2026-03-15 | 1787<sub>(+4) | 2130<sub>(+110) | 2180<sub>(+5) |  |
| 1.4.0 | 2026-03-14 | 1783<sub>(+152) | 2020<sub>(+99) | 2175<sub>(+180) |  |
| 1.3.0 | 2026-03-05 | 1631<sub>(+60) | 1921<sub>(+130) | 1995<sub>(+56) |  |
| 1.2.0 | 2026-02-09 | 1571<sub>(+67) | 1791<sub>(+99) | 1939<sub>(+121) |  |
| 1.1.0 | 2026-02-03 | 1504<sub>(+324) | 1692<sub>(+117) | 1818<sub>(+183) |  |
| 1.0.0 | 2026-02-01 | 1180<sub>(-31) | 1575<sub>(+151) | 1635<sub>(+112) |  |
| 0.2.0 | 2025-11-16 | 1211 | 1424 | 1523 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Zeppelin+<version>&body=###%20Engine%20name%0AZeppelin%0A%0A###%20Version%0A1.5.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-01 05:45:25

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.4.2", "1.5.0"]
  y-axis "Elo Rating" 1600 --> 2200
  line "E1: STC (8.0+0.08s)" [1623, 1774]
  line "E1: LTC (60.0+0.60s)" [2007, 1980]
  line "E1: VLTC (2m24s+1.12s)" [1875, 2176]
  line "P1: STC (8.0+0.08s)" [1733, 1897]
  line "P1: LTC (60.0+0.60s)" [1964, 2044]
  line "P1: VLTC (2m24s+1.12s)" [1945, 2142]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.2.0", "1.0.0", "1.1.0", "1.2.0", "1.3.0", "1.4.0", "1.4.1", "1.4.2", "1.5.0"]
  y-axis "Elo Rating" 1100 --> 2300
  line "T1: STC (8.0+0.08s)" [1211, 1180, 1504, 1571, 1631, 1783, 1787, 1800, 1913]
  line "T1: LTC (60.0+0.60s)" [1424, 1575, 1692, 1791, 1921, 2020, 2130, 2068, 2188]
  line "T1: VLTC (2m24s+1.12s)" [1523, 1635, 1818, 1939, 1995, 2175, 2180, 2221, 2263]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2263 | 26 | 502 | 50% | 2260 | 28% |
|  |  | P1 | 2142 | 34 | 320 | 48% | 2157 | 22% |
|  |  | E1 | 2176 | 28 | 448 | 48% | 2188 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2188 | 26 | 518 | 52% | 2171 | 23% |
|  |  | P1 | 2044 | 38 | 272 | 49% | 2074 | 15% |
|  |  | E1 | 1980 | 29 | 458 | 52% | 1974 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1913 | 24 | 620 | 49% | 1914 | 18% |
|  |  | P1 | 1897 | 39 | 244 | 51% | 1913 | 21% |
|  |  | E1 | 1774 | 27 | 484 | 44% | 1836 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.2 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2221 | 36 | 278 | 54% | 2180 | 23% |
|  |  | P1 | 1945 | 60 | 118 | 54% | 1912 | 11% |
|  |  | E1 | 1875 | 48 | 160 | 56% | 1812 | 19% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2068 | 36 | 280 | 45% | 2118 | 21% |
|  |  | P1 | 1964 | 56 | 114 | 47% | 1999 | 23% |
|  |  | E1 | 2007 | 47 | 178 | 42% | 2113 | 16% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1800 | 41 | 208 | 52% | 1779 | 23% |
|  |  | P1 | 1733 | 64 | 108 | 54% | 1747 | 14% |
|  |  | E1 | 1623 | 49 | 162 | 48% | 1661 | 17% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2180 | 32 | 340 | 50% | 2184 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2130 | 39 | 230 | 54% | 2097 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1787 | 41 | 216 | 53% | 1759 | 19% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2175 | 36 | 272 | 48% | 2196 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2020 | 40 | 218 | 52% | 2005 | 22% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1783 | 41 | 206 | 51% | 1775 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1995 | 39 | 224 | 50% | 1997 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1921 | 39 | 232 | 49% | 1935 | 20% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1631 | 44 | 182 | 49% | 1636 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1939 | 38 | 254 | 46% | 1978 | 17% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1791 | 41 | 216 | 50% | 1787 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1571 | 43 | 198 | 49% | 1575 | 15% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1818 | 38 | 258 | 55% | 1762 | 17% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1692 | 45 | 178 | 47% | 1724 | 22% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1504 | 48 | 160 | 53% | 1473 | 17% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1635 | 48 | 162 | 51% | 1621 | 12% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1575 | 46 | 178 | 46% | 1616 | 16% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1180 | 65 | 80 | 47% | 1208 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1523 | 37 | 290 | 42% | 1655 | 19% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1424 | 43 | 218 | 48% | 1461 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1211 | 118 | 30 | 33% | 1413 | 13% |