# Engine: KnightStalker

Author: Ted Summers

Home: https://github.com/tedsummers/KnightStalker

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-11-26 | 1898<sub>(+93) | 2182<sub>(+138) | 2218<sub>(+134) |  |
| 2.5.0 | 2026-11-24 | 1805<sub>(+343) | 2044<sub>(+297) | 2084<sub>(+284) |  |
| 1.1.0 | 2026-11-15 | 1462 | 1747 | 1800 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-11-26 | 1881<sub>(+98) | 2068<sub>(+125) | 2218<sub>(+116) |  |
| 2.5.0 | 2026-11-24 | 1783<sub>(+309) | 1943<sub>(+266) | 2102<sub>(+375) |  |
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

Generated: 2026-12-03 05:40:12

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.1.0", "2.5.0", "3.0.0"]
  y-axis "Elo Rating" 1400 --> 2300
  line "E1: STC (8.0+0.08s)" [1462, 1805, 1898]
  line "E1: LTC (60.0+0.60s)" [1747, 2044, 2182]
  line "E1: VLTC (2m24s+1.12s)" [1800, 2084, 2218]
  line "P1: STC (8.0+0.08s)" [1474, 1783, 1881]
  line "P1: LTC (60.0+0.60s)" [1677, 1943, 2068]
  line "P1: VLTC (2m24s+1.12s)" [1727, 2102, 2218]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2218 | 52 | 124 | 53% | 2190 | 25% |
|  |  | E1 | 2218 | 41 | 200 | 52% | 2196 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2068 | 48 | 144 | 52% | 2052 | 27% |
|  |  | E1 | 2182 | 40 | 210 | 52% | 2157 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1881 | 39 | 216 | 48% | 1899 | 28% |
|  |  | E1 | 1898 | 43 | 192 | 52% | 1878 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2084 | 39 | 226 | 53% | 2059 | 28% |
|  |  | P1 | 2102 | 57 | 104 | 55% | 2057 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2044 | 44 | 178 | 54% | 2003 | 28% |
|  |  | P1 | 1943 | 55 | 120 | 50% | 1948 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1805 | 43 | 192 | 48% | 1816 | 23% |
|  |  | P1 | 1783 | 59 | 106 | 54% | 1742 | 15% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1727 | 55 | 118 | 45% | 1791 | 24% |
|  |  | E1 | 1800 | 43 | 192 | 51% | 1810 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1677 | 48 | 148 | 51% | 1670 | 26% |
|  |  | E1 | 1747 | 46 | 180 | 48% | 1794 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1474 | 50 | 148 | 43% | 1605 | 24% |
|  |  | E1 | 1462 | 44 | 196 | 46% | 1532 | 20% |