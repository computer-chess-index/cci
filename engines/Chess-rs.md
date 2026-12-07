# Engine: Chess-rs

Author: Tom Cant

Home: https://github.com/tomcant/chess-rs

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2025-12-31 | 1619<sub>(+39) | 1837<sub>(+27) | 1910<sub>(+36) |  |
| 0.6.0 | 2025-11-11 | 1580 | 1810 | 1874 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2025-12-31 | 1621<sub>(+20) | 1890<sub>(+94) | 1943<sub>(+56) |  |
| 0.6.0 | 2025-11-11 | 1601 | 1796 | 1887 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2025-12-31 | 1702<sub>(+17) | 1931<sub>(+65) | 2028<sub>(+39) |  |
| 0.6.0 | 2025-11-11 | 1685<sub>(+99) | 1866<sub>(+68) | 1989<sub>(+94) |  |
| 0.5.0 | 2025-11-03 | 1586 | 1798 | 1895 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Chess-rs+<version>&body=###%20Engine%20name%0AChess-rs%0A%0A###%20Version%0A0.7.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 05:58:36

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.6.0", "0.7.0"]
  y-axis "Elo Rating" 1500 --> 2000
  line "E1: STC (8.0+0.08s)" [1580, 1619]
  line "E1: LTC (60.0+0.60s)" [1810, 1837]
  line "E1: VLTC (2m24s+1.12s)" [1874, 1910]
  line "P1: STC (8.0+0.08s)" [1601, 1621]
  line "P1: LTC (60.0+0.60s)" [1796, 1890]
  line "P1: VLTC (2m24s+1.12s)" [1887, 1943]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.5.0", "0.6.0", "0.7.0"]
  y-axis "Elo Rating" 1500 --> 2100
  line "T1: STC (8.0+0.08s)" [1586, 1685, 1702]
  line "T1: LTC (60.0+0.60s)" [1798, 1866, 1931]
  line "T1: VLTC (2m24s+1.12s)" [1895, 1989, 2028]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1943 | 39 | 240 | 48% | 2007 | 23% |
|  |  | E1 | 1910 | 33 | 331 | 52% | 1910 | 24% |
|  |  | T1 | 2028 | 24 | 644 | 48% | 2041 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1890 | 39 | 252 | 49% | 1922 | 19% |
|  |  | E1 | 1837 | 30 | 402 | 50% | 1851 | 23% |
|  |  | T1 | 1931 | 23 | 650 | 49% | 1935 | 22% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1621 | 36 | 274 | 50% | 1646 | 20% |
|  |  | E1 | 1619 | 30 | 394 | 49% | 1638 | 23% |
|  |  | T1 | 1702 | 22 | 762 | 50% | 1697 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1874 | 48 | 168 | 49% | 1867 | 20% |
|  |  | T1 | 1989 | 44 | 184 | 49% | 1998 | 21% |
|  |  | P1 | 1887 | 57 | 128 | 35% | 2114 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1810 | 46 | 174 | 44% | 1877 | 20% |
|  |  | T1 | 1866 | 50 | 146 | 50% | 1868 | 21% |
|  |  | P1 | 1796 | 50 | 144 | 46% | 1854 | 22% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1580 | 42 | 214 | 51% | 1550 | 20% |
|  |  | T1 | 1685 | 54 | 124 | 50% | 1683 | 18% |
|  |  | P1 | 1601 | 57 | 134 | 37% | 1800 | 14% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1895 | 49 | 148 | 49% | 1905 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1798 | 46 | 176 | 47% | 1833 | 18% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1586 | 49 | 156 | 47% | 1616 | 16% |