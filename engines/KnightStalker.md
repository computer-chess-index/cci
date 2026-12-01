# Engine: KnightStalker

Author: Ted Summers

Home: https://github.com/tedsummers/KnightStalker

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-11-26 | 1899<sub>(+94) | 2192<sub>(+148) | 2217<sub>(+133) |  |
| 2.5.0 | 2026-11-24 | 1805<sub>(+342) | 2044<sub>(+298) | 2084<sub>(+286) |  |
| 1.1.0 | 2026-11-15 | 1463 | 1746 | 1798 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-11-26 | 1875<sub>(+92) | 2063<sub>(+118) | 2218<sub>(+116) |  |
| 2.5.0 | 2026-11-24 | 1783<sub>(+309) | 1945<sub>(+267) | 2102<sub>(+374) |  |
| 1.1.0 | 2026-11-15 | 1474 | 1678 | 1728 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-15 | 1474 | 1678 | 1728 |  |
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

Generated: 2026-12-01 05:39:40

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.1.0", "2.5.0", "3.0.0"]
  y-axis "Elo Rating" 1400 --> 2300
  line "E1: STC (8.0+0.08s)" [1463, 1805, 1899]
  line "E1: LTC (60.0+0.60s)" [1746, 2044, 2192]
  line "E1: VLTC (2m24s+1.12s)" [1798, 2084, 2217]
  line "P1: STC (8.0+0.08s)" [1474, 1783, 1875]
  line "P1: LTC (60.0+0.60s)" [1678, 1945, 2063]
  line "P1: VLTC (2m24s+1.12s)" [1728, 2102, 2218]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2218 | 55 | 112 | 53% | 2188 | 26% |
|  |  | E1 | 2217 | 42 | 184 | 52% | 2195 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2063 | 49 | 138 | 51% | 2052 | 27% |
|  |  | E1 | 2192 | 42 | 190 | 54% | 2153 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1875 | 40 | 204 | 47% | 1899 | 28% |
|  |  | E1 | 1899 | 43 | 192 | 52% | 1879 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2084 | 39 | 226 | 53% | 2060 | 28% |
|  |  | P1 | 2102 | 57 | 104 | 55% | 2057 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2044 | 44 | 178 | 54% | 2003 | 28% |
|  |  | P1 | 1945 | 57 | 112 | 50% | 1947 | 20% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1783 | 61 | 102 | 54% | 1740 | 14% |
|  |  | E1 | 1805 | 43 | 192 | 48% | 1817 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1728 | 55 | 118 | 45% | 1793 | 24% |
|  |  | E1 | 1798 | 43 | 192 | 51% | 1809 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1678 | 48 | 148 | 51% | 1671 | 26% |
|  |  | E1 | 1746 | 46 | 180 | 48% | 1794 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1474 | 50 | 148 | 43% | 1605 | 24% |
|  |  | E1 | 1463 | 44 | 196 | 46% | 1532 | 20% |