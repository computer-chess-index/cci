# Engine: Jace

Author: Glen Carbon

Home: https://github.com/jsgroby/jace

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.2 | 2026-11-16 | 1763<sub>(+8) | 2037<sub>(-2) | 2117<sub>(+34) |  |
| 1.5.1 | 2026-11-05 | 1755<sub>(+69) | 2039<sub>(+64) | 2083<sub>(+13) |  |
| 1.4 | 2026-10-15 | 1686 | 1975 | 2070 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.2 | 2026-11-16 | 1739<sub>(-34) | 1989<sub>(+11) | 2032<sub>(+8) |  |
| 1.5.1 | 2026-11-05 | 1773<sub>(+65) | 1978<sub>(+47) | 2024<sub>(-17) |  |
| 1.4 | 2026-10-15 | 1708 | 1931 | 2041 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-10-15 | 1708 | 1931 | 2041 |  |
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

Generated: 2026-12-02 05:39:30

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.4", "1.5.1", "1.5.2"]
  y-axis "Elo Rating" 1600 --> 2200
  line "E1: STC (8.0+0.08s)" [1686, 1755, 1763]
  line "E1: LTC (60.0+0.60s)" [1975, 2039, 2037]
  line "E1: VLTC (2m24s+1.12s)" [2070, 2083, 2117]
  line "P1: STC (8.0+0.08s)" [1708, 1773, 1739]
  line "P1: LTC (60.0+0.60s)" [1931, 1978, 1989]
  line "P1: VLTC (2m24s+1.12s)" [2041, 2024, 2032]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2032 | 45 | 176 | 51% | 2024 | 19% |
|  |  | E1 | 2117 | 41 | 212 | 46% | 2172 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1989 | 57 | 100 | 50% | 1993 | 30% |
|  |  | E1 | 2037 | 36 | 292 | 43% | 2147 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1739 | 57 | 104 | 52% | 1717 | 23% |
|  |  | E1 | 1763 | 46 | 174 | 45% | 1813 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2083 | 33 | 344 | 46% | 2126 | 21% |
|  |  | P1 | 2024 | 40 | 244 | 44% | 2068 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1978 | 44 | 178 | 48% | 2002 | 24% |
|  |  | E1 | 2039 | 38 | 256 | 51% | 2028 | 20% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1773 | 42 | 204 | 52% | 1755 | 20% |
|  |  | E1 | 1755 | 37 | 262 | 50% | 1755 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2041 | 56 | 112 | 51% | 2028 | 19% |
|  |  | E1 | 2070 | 41 | 214 | 53% | 2040 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1931 | 53 | 120 | 49% | 1941 | 28% |
|  |  | E1 | 1975 | 35 | 290 | 54% | 1943 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1708 | 53 | 128 | 49% | 1720 | 20% |
|  |  | E1 | 1686 | 43 | 190 | 47% | 1720 | 18% |