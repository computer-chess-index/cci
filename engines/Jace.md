# Engine: Jace

Author: Glen Carbon

Home: https://github.com/jsgroby/jace

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.2 | 2026-11-16 | 1763<sub>(+8) | 2037<sub>(-3) | 2122<sub>(+39) |  |
| 1.5.1 | 2026-11-05 | 1755<sub>(+51) | 2040<sub>(+66) | 2083<sub>(+12) |  |
| 1.4 | 2026-10-15 | 1704 | 1974 | 2071 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.2 | 2026-11-16 | 1744<sub>(-35) | 1994<sub>(+9) | 2037<sub>(+8) |  |
| 1.5.1 | 2026-11-05 | 1779<sub>(+64) | 1985<sub>(+46) | 2029<sub>(-19) |  |
| 1.4 | 2026-10-15 | 1715 | 1939 | 2048 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-10-15 | 1715 | 1939 | 2048 |  |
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

Generated: 2026-11-30 05:39:22

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.4", "1.5.1", "1.5.2"]
  y-axis "Elo Rating" 1700 --> 2200
  line "E1: STC (8.0+0.08s)" [1704, 1755, 1763]
  line "E1: LTC (60.0+0.60s)" [1974, 2040, 2037]
  line "E1: VLTC (2m24s+1.12s)" [2071, 2083, 2122]
  line "P1: STC (8.0+0.08s)" [1715, 1779, 1744]
  line "P1: LTC (60.0+0.60s)" [1939, 1985, 1994]
  line "P1: VLTC (2m24s+1.12s)" [2048, 2029, 2037]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2037 | 45 | 176 | 51% | 2030 | 19% |
|  |  | E1 | 2122 | 42 | 204 | 47% | 2175 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1994 | 57 | 100 | 50% | 1998 | 30% |
|  |  | E1 | 2037 | 36 | 292 | 43% | 2147 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1744 | 57 | 104 | 52% | 1724 | 23% |
|  |  | E1 | 1763 | 46 | 174 | 45% | 1813 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2083 | 33 | 344 | 46% | 2126 | 21% |
|  |  | P1 | 2029 | 40 | 244 | 44% | 2075 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2040 | 38 | 256 | 51% | 2028 | 20% |
|  |  | P1 | 1985 | 44 | 178 | 48% | 2007 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1755 | 37 | 262 | 50% | 1755 | 18% |
|  |  | P1 | 1779 | 42 | 204 | 52% | 1760 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2048 | 56 | 112 | 51% | 2033 | 19% |
|  |  | E1 | 2071 | 42 | 202 | 53% | 2037 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1939 | 54 | 116 | 49% | 1947 | 26% |
|  |  | E1 | 1974 | 35 | 286 | 53% | 1941 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1715 | 53 | 128 | 49% | 1727 | 20% |
|  |  | E1 | 1704 | 49 | 150 | 47% | 1728 | 17% |