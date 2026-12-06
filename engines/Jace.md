# Engine: Jace

Author: Glen Carbon

Home: https://github.com/jsgroby/jace

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.2 | 2026-11-16 | 1717<sub>(+8) | 1995<sub>(+5) | 2068<sub>(+34) |  |
| 1.5.1 | 2026-11-05 | 1709<sub>(+42) | 1990<sub>(+62) | 2034<sub>(+5) |  |
| 1.4 | 2026-10-15 | 1667 | 1928 | 2029 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.2 | 2026-11-16 | 1755<sub>(-18) | 1985<sub>(+6) | 2032<sub>(+10) |  |
| 1.5.1 | 2026-11-05 | 1773<sub>(+73) | 1979<sub>(+53) | 2022<sub>(-15) |  |
| 1.4 | 2026-10-15 | 1700 | 1926 | 2037 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-10-15 | 1700 | 1926 | 2037 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Jace+<version>&body=###%20Engine%20name%0AJace%0A%0A###%20Version%0A1.5.2" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 09:06:24

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.4", "1.5.1", "1.5.2"]
  y-axis "Elo Rating" 1600 --> 2100
  line "E1: STC (8.0+0.08s)" [1667, 1709, 1717]
  line "E1: LTC (60.0+0.60s)" [1928, 1990, 1995]
  line "E1: VLTC (2m24s+1.12s)" [2029, 2034, 2068]
  line "P1: STC (8.0+0.08s)" [1700, 1773, 1755]
  line "P1: LTC (60.0+0.60s)" [1926, 1979, 1985]
  line "P1: VLTC (2m24s+1.12s)" [2037, 2022, 2032]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2032 | 45 | 176 | 51% | 2024 | 19% |
|  |  | E1 | 2068 | 41 | 212 | 46% | 2124 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1985 | 53 | 116 | 50% | 1993 | 28% |
|  |  | E1 | 1995 | 35 | 300 | 44% | 2094 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1755 | 56 | 108 | 54% | 1717 | 22% |
|  |  | E1 | 1717 | 46 | 174 | 45% | 1767 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2034 | 33 | 344 | 46% | 2078 | 21% |
|  |  | P1 | 2022 | 40 | 244 | 44% | 2067 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1990 | 38 | 256 | 51% | 1979 | 20% |
|  |  | P1 | 1979 | 44 | 178 | 48% | 2002 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1773 | 42 | 204 | 52% | 1754 | 20% |
|  |  | E1 | 1709 | 37 | 262 | 50% | 1709 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2037 | 55 | 116 | 51% | 2028 | 19% |
|  |  | E1 | 2029 | 39 | 230 | 53% | 1995 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1926 | 51 | 126 | 48% | 1940 | 27% |
|  |  | E1 | 1928 | 33 | 310 | 53% | 1898 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1700 | 52 | 132 | 48% | 1719 | 19% |
|  |  | E1 | 1667 | 41 | 214 | 50% | 1671 | 17% |