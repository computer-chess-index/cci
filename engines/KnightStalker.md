# Engine: KnightStalker

Author: Ted Summers

Home: https://github.com/tedsummers/KnightStalker

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-11-26 | 1898<sub>(+94) | 2196<sub>(+152) | 2213<sub>(+129) |  |
| 2.5.0 | 2026-11-24 | 1804<sub>(+342) | 2044<sub>(+298) | 2084<sub>(+286) |  |
| 1.1.0 | 2026-11-15 | 1462 | 1746 | 1798 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-11-26 | 1882<sub>(+105) | 2074<sub>(+116) | 2221<sub>(+115) |  |
| 2.5.0 | 2026-11-24 | 1777<sub>(+299) | 1958<sub>(+277) | 2106<sub>(+375) |  |
| 1.1.0 | 2026-11-15 | 1478 | 1681 | 1731 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-15 | 1478 | 1681 | 1731 |  |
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

Generated: 2026-11-30 05:39:32

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.1.0", "2.5.0", "3.0.0"]
  y-axis "Elo Rating" 1400 --> 2300
  line "E1: STC (8.0+0.08s)" [1462, 1804, 1898]
  line "E1: LTC (60.0+0.60s)" [1746, 2044, 2196]
  line "E1: VLTC (2m24s+1.12s)" [1798, 2084, 2213]
  line "P1: STC (8.0+0.08s)" [1478, 1777, 1882]
  line "P1: LTC (60.0+0.60s)" [1681, 1958, 2074]
  line "P1: VLTC (2m24s+1.12s)" [1731, 2106, 2221]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2221 | 55 | 112 | 53% | 2190 | 26% |
|  |  | E1 | 2213 | 43 | 176 | 52% | 2195 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2074 | 53 | 120 | 52% | 2055 | 28% |
|  |  | E1 | 2196 | 43 | 182 | 55% | 2152 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1882 | 42 | 192 | 47% | 1902 | 28% |
|  |  | E1 | 1898 | 45 | 176 | 52% | 1879 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2084 | 39 | 226 | 53% | 2059 | 28% |
|  |  | P1 | 2106 | 57 | 104 | 55% | 2061 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2044 | 44 | 178 | 54% | 2002 | 28% |
|  |  | P1 | 1958 | 58 | 108 | 51% | 1949 | 20% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1804 | 43 | 192 | 48% | 1816 | 23% |
|  |  | P1 | 1777 | 62 | 98 | 53% | 1742 | 14% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1731 | 55 | 118 | 45% | 1796 | 24% |
|  |  | E1 | 1798 | 43 | 192 | 51% | 1809 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1681 | 48 | 148 | 51% | 1673 | 26% |
|  |  | E1 | 1746 | 46 | 180 | 48% | 1793 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1478 | 50 | 148 | 43% | 1608 | 24% |
|  |  | E1 | 1462 | 44 | 196 | 46% | 1532 | 20% |