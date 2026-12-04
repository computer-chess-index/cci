# Engine: Jace

Author: Glen Carbon

Home: https://github.com/jsgroby/jace

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.2 | 2026-11-16 | 1766<sub>(+8) | 2044<sub>(+5) | 2117<sub>(+34) |  |
| 1.5.1 | 2026-11-05 | 1758<sub>(+42) | 2039<sub>(+61) | 2083<sub>(+13) |  |
| 1.4 | 2026-10-15 | 1716 | 1978 | 2070 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.2 | 2026-11-16 | 1742<sub>(-35) | 2001<sub>(+18) | 2034<sub>(+8) |  |
| 1.5.1 | 2026-11-05 | 1777<sub>(+67) | 1983<sub>(+48) | 2026<sub>(-14) |  |
| 1.4 | 2026-10-15 | 1710 | 1935 | 2040 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-10-15 | 1710 | 1935 | 2040 |  |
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

Generated: 2026-12-04 05:39:33

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.4", "1.5.1", "1.5.2"]
  y-axis "Elo Rating" 1700 --> 2200
  line "E1: STC (8.0+0.08s)" [1716, 1758, 1766]
  line "E1: LTC (60.0+0.60s)" [1978, 2039, 2044]
  line "E1: VLTC (2m24s+1.12s)" [2070, 2083, 2117]
  line "P1: STC (8.0+0.08s)" [1710, 1777, 1742]
  line "P1: LTC (60.0+0.60s)" [1935, 1983, 2001]
  line "P1: VLTC (2m24s+1.12s)" [2040, 2026, 2034]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2034 | 45 | 176 | 51% | 2028 | 19% |
|  |  | E1 | 2117 | 41 | 212 | 46% | 2171 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2001 | 54 | 112 | 51% | 1997 | 29% |
|  |  | E1 | 2044 | 35 | 300 | 44% | 2142 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1742 | 57 | 104 | 52% | 1720 | 23% |
|  |  | E1 | 1766 | 46 | 174 | 45% | 1816 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2026 | 40 | 244 | 44% | 2071 | 18% |
|  |  | E1 | 2083 | 33 | 344 | 46% | 2125 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2039 | 38 | 256 | 51% | 2028 | 20% |
|  |  | P1 | 1983 | 44 | 178 | 48% | 2006 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1758 | 37 | 262 | 50% | 1758 | 18% |
|  |  | P1 | 1777 | 42 | 204 | 52% | 1758 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2040 | 55 | 116 | 51% | 2032 | 19% |
|  |  | E1 | 2070 | 41 | 214 | 53% | 2040 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1935 | 53 | 120 | 49% | 1945 | 28% |
|  |  | E1 | 1978 | 34 | 306 | 53% | 1945 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1710 | 53 | 128 | 49% | 1723 | 20% |
|  |  | E1 | 1716 | 42 | 206 | 50% | 1720 | 17% |