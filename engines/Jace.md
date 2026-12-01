# Engine: Jace

Author: Glen Carbon

Home: https://github.com/jsgroby/jace

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.2 | 2026-11-16 | 1764<sub>(+8) | 2039<sub>(-1) | 2118<sub>(+34) |  |
| 1.5.1 | 2026-11-05 | 1756<sub>(+52) | 2040<sub>(+65) | 2084<sub>(+14) |  |
| 1.4 | 2026-10-15 | 1704 | 1975 | 2070 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.2 | 2026-11-16 | 1742<sub>(-35) | 1991<sub>(+9) | 2034<sub>(+8) |  |
| 1.5.1 | 2026-11-05 | 1777<sub>(+65) | 1982<sub>(+49) | 2026<sub>(-18) |  |
| 1.4 | 2026-10-15 | 1712 | 1933 | 2044 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-10-15 | 1712 | 1933 | 2044 |  |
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

Generated: 2026-12-01 05:39:29

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.4", "1.5.1", "1.5.2"]
  y-axis "Elo Rating" 1700 --> 2200
  line "E1: STC (8.0+0.08s)" [1704, 1756, 1764]
  line "E1: LTC (60.0+0.60s)" [1975, 2040, 2039]
  line "E1: VLTC (2m24s+1.12s)" [2070, 2084, 2118]
  line "P1: STC (8.0+0.08s)" [1712, 1777, 1742]
  line "P1: LTC (60.0+0.60s)" [1933, 1982, 1991]
  line "P1: VLTC (2m24s+1.12s)" [2044, 2026, 2034]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2034 | 45 | 176 | 51% | 2026 | 19% |
|  |  | E1 | 2118 | 41 | 212 | 46% | 2174 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1991 | 57 | 100 | 50% | 1995 | 30% |
|  |  | E1 | 2039 | 36 | 292 | 43% | 2147 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1742 | 57 | 104 | 52% | 1721 | 23% |
|  |  | E1 | 1764 | 46 | 174 | 45% | 1814 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2084 | 33 | 344 | 46% | 2128 | 21% |
|  |  | P1 | 2026 | 40 | 244 | 44% | 2071 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2040 | 38 | 256 | 51% | 2028 | 20% |
|  |  | P1 | 1982 | 44 | 178 | 48% | 2005 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1777 | 42 | 204 | 52% | 1758 | 20% |
|  |  | E1 | 1756 | 37 | 262 | 50% | 1755 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2044 | 56 | 112 | 51% | 2030 | 19% |
|  |  | E1 | 2070 | 41 | 214 | 53% | 2040 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1933 | 53 | 120 | 49% | 1944 | 28% |
|  |  | E1 | 1975 | 35 | 286 | 53% | 1943 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1712 | 53 | 128 | 49% | 1724 | 20% |
|  |  | E1 | 1704 | 49 | 150 | 47% | 1729 | 17% |