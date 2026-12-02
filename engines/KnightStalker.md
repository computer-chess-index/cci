# Engine: KnightStalker

Author: Ted Summers

Home: https://github.com/tedsummers/KnightStalker

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-11-26 | 1899<sub>(+95) | 2182<sub>(+138) | 2215<sub>(+131) |  |
| 2.5.0 | 2026-11-24 | 1804<sub>(+342) | 2044<sub>(+298) | 2084<sub>(+286) |  |
| 1.1.0 | 2026-11-15 | 1462 | 1746 | 1798 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-11-26 | 1881<sub>(+100) | 2066<sub>(+123) | 2215<sub>(+116) |  |
| 2.5.0 | 2026-11-24 | 1781<sub>(+309) | 1943<sub>(+268) | 2099<sub>(+376) |  |
| 1.1.0 | 2026-11-15 | 1472 | 1675 | 1723 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-15 | 1472 | 1675 | 1723 |  |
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

Generated: 2026-12-02 05:39:41

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.1.0", "2.5.0", "3.0.0"]
  y-axis "Elo Rating" 1400 --> 2300
  line "E1: STC (8.0+0.08s)" [1462, 1804, 1899]
  line "E1: LTC (60.0+0.60s)" [1746, 2044, 2182]
  line "E1: VLTC (2m24s+1.12s)" [1798, 2084, 2215]
  line "P1: STC (8.0+0.08s)" [1472, 1781, 1881]
  line "P1: LTC (60.0+0.60s)" [1675, 1943, 2066]
  line "P1: VLTC (2m24s+1.12s)" [1723, 2099, 2215]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2215 | 52 | 124 | 53% | 2188 | 25% |
|  |  | E1 | 2215 | 41 | 196 | 52% | 2196 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2066 | 49 | 140 | 52% | 2049 | 26% |
|  |  | E1 | 2182 | 40 | 210 | 52% | 2157 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1881 | 39 | 212 | 48% | 1895 | 28% |
|  |  | E1 | 1899 | 43 | 192 | 52% | 1879 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2084 | 39 | 226 | 53% | 2059 | 28% |
|  |  | P1 | 2099 | 57 | 104 | 55% | 2055 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1943 | 57 | 112 | 50% | 1944 | 20% |
|  |  | E1 | 2044 | 44 | 178 | 54% | 2002 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1781 | 61 | 102 | 54% | 1736 | 14% |
|  |  | E1 | 1804 | 43 | 192 | 48% | 1816 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1723 | 55 | 118 | 45% | 1789 | 24% |
|  |  | E1 | 1798 | 43 | 192 | 51% | 1809 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1675 | 48 | 148 | 51% | 1667 | 26% |
|  |  | E1 | 1746 | 46 | 180 | 48% | 1793 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1472 | 50 | 148 | 43% | 1601 | 24% |
|  |  | E1 | 1462 | 44 | 196 | 46% | 1532 | 20% |