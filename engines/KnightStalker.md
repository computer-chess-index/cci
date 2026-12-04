# Engine: KnightStalker

Author: Ted Summers

Home: https://github.com/tedsummers/KnightStalker

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-11-26 | 1908<sub>(+103) | 2168<sub>(+127) | 2206<sub>(+122) |  |
| 2.5.0 | 2026-11-24 | 1805<sub>(+342) | 2041<sub>(+293) | 2084<sub>(+283) |  |
| 1.1.0 | 2026-11-15 | 1463 | 1748 | 1801 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-11-26 | 1881<sub>(+99) | 2070<sub>(+122) | 2218<sub>(+107) |  |
| 2.5.0 | 2026-11-24 | 1782<sub>(+308) | 1948<sub>(+271) | 2111<sub>(+384) |  |
| 1.1.0 | 2026-11-15 | 1474 | 1677 | 1727 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-15 | 1474 | 1677 | 1727 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+KnightStalker+<version>&body=###%20Engine%20name%0AKnightStalker%0A%0A###%20Version%0A3.0.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-04 05:39:44

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.1.0", "2.5.0", "3.0.0"]
  y-axis "Elo Rating" 1400 --> 2300
  line "E1: STC (8.0+0.08s)" [1463, 1805, 1908]
  line "E1: LTC (60.0+0.60s)" [1748, 2041, 2168]
  line "E1: VLTC (2m24s+1.12s)" [1801, 2084, 2206]
  line "P1: STC (8.0+0.08s)" [1474, 1782, 1881]
  line "P1: LTC (60.0+0.60s)" [1677, 1948, 2070]
  line "P1: VLTC (2m24s+1.12s)" [1727, 2111, 2218]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2218 | 52 | 124 | 53% | 2191 | 25% |
|  |  | E1 | 2206 | 40 | 208 | 51% | 2196 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2070 | 48 | 144 | 52% | 2053 | 27% |
|  |  | E1 | 2168 | 39 | 226 | 51% | 2159 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1881 | 39 | 216 | 48% | 1899 | 28% |
|  |  | E1 | 1908 | 39 | 240 | 52% | 1891 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2111 | 55 | 108 | 56% | 2059 | 30% |
|  |  | E1 | 2084 | 39 | 226 | 53% | 2059 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2041 | 43 | 182 | 54% | 2003 | 28% |
|  |  | P1 | 1948 | 53 | 128 | 50% | 1948 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1805 | 43 | 192 | 48% | 1817 | 23% |
|  |  | P1 | 1782 | 59 | 106 | 54% | 1742 | 15% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1727 | 55 | 118 | 45% | 1791 | 24% |
|  |  | E1 | 1801 | 43 | 192 | 51% | 1812 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1677 | 48 | 148 | 51% | 1669 | 26% |
|  |  | E1 | 1748 | 46 | 180 | 48% | 1796 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1474 | 50 | 148 | 43% | 1604 | 24% |
|  |  | E1 | 1463 | 44 | 196 | 46% | 1534 | 20% |