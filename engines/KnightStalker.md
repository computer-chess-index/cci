# Engine: KnightStalker

Author: Ted Summers

Home: https://github.com/tedsummers/KnightStalker

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-11-26 | 1898<sub>(+94) | 2195<sub>(+151) | 2211<sub>(+128) |  |
| 2.5.0 | 2026-11-24 | 1804<sub>(+342) | 2044<sub>(+298) | 2083<sub>(+286) |  |
| 1.1.0 | 2026-11-15 | 1462 | 1746 | 1797 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-11-26 | 1879<sub>(+105) | 2072<sub>(+116) | 2218<sub>(+115) |  |
| 2.5.0 | 2026-11-24 | 1774<sub>(+297) | 1956<sub>(+275) | 2103<sub>(+374) |  |
| 1.1.0 | 2026-11-15 | 1477 | 1681 | 1729 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-15 | 1477 | 1681 | 1729 |  |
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

Generated: 2026-11-29 05:39:28

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.1.0", "2.5.0", "3.0.0"]
  y-axis "Elo Rating" 1400 --> 2300
  line "E1: STC (8.0+0.08s)" [1462, 1804, 1898]
  line "E1: LTC (60.0+0.60s)" [1746, 2044, 2195]
  line "E1: VLTC (2m24s+1.12s)" [1797, 2083, 2211]
  line "P1: STC (8.0+0.08s)" [1477, 1774, 1879]
  line "P1: LTC (60.0+0.60s)" [1681, 1956, 2072]
  line "P1: VLTC (2m24s+1.12s)" [1729, 2103, 2218]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2218 | 55 | 112 | 53% | 2188 | 26% |
|  |  | E1 | 2211 | 43 | 176 | 52% | 2195 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2072 | 53 | 120 | 52% | 2052 | 28% |
|  |  | E1 | 2195 | 43 | 182 | 55% | 2151 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1879 | 42 | 192 | 47% | 1901 | 28% |
|  |  | E1 | 1898 | 45 | 176 | 52% | 1878 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2103 | 57 | 104 | 55% | 2059 | 29% |
|  |  | E1 | 2083 | 39 | 218 | 53% | 2057 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1956 | 58 | 108 | 51% | 1948 | 20% |
|  |  | E1 | 2044 | 44 | 178 | 54% | 2002 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1774 | 62 | 98 | 53% | 1740 | 14% |
|  |  | E1 | 1804 | 43 | 192 | 48% | 1816 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1729 | 55 | 118 | 45% | 1794 | 24% |
|  |  | E1 | 1797 | 43 | 192 | 51% | 1808 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1681 | 48 | 148 | 51% | 1673 | 26% |
|  |  | E1 | 1746 | 46 | 180 | 48% | 1794 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1477 | 50 | 148 | 43% | 1608 | 24% |
|  |  | E1 | 1462 | 44 | 196 | 46% | 1532 | 20% |