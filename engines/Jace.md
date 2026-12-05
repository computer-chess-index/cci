# Engine: Jace

Author: Glen Carbon

Home: https://github.com/jsgroby/jace

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.2 | 2026-11-16 | 1720<sub>(+8) | 1998<sub>(+5) | 2071<sub>(+34) |  |
| 1.5.1 | 2026-11-05 | 1712<sub>(+42) | 1993<sub>(+62) | 2037<sub>(+5) |  |
| 1.4 | 2026-10-15 | 1670 | 1931 | 2032 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.2 | 2026-11-16 | 1744<sub>(-35) | 1991<sub>(+5) | 2037<sub>(+8) |  |
| 1.5.1 | 2026-11-05 | 1779<sub>(+66) | 1986<sub>(+49) | 2029<sub>(-14) |  |
| 1.4 | 2026-10-15 | 1713 | 1937 | 2043 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-10-15 | 1713 | 1937 | 2043 |  |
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

Generated: 2026-12-05 05:39:32

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.4", "1.5.1", "1.5.2"]
  y-axis "Elo Rating" 1600 --> 2100
  line "E1: STC (8.0+0.08s)" [1670, 1712, 1720]
  line "E1: LTC (60.0+0.60s)" [1931, 1993, 1998]
  line "E1: VLTC (2m24s+1.12s)" [2032, 2037, 2071]
  line "P1: STC (8.0+0.08s)" [1713, 1779, 1744]
  line "P1: LTC (60.0+0.60s)" [1937, 1986, 1991]
  line "P1: VLTC (2m24s+1.12s)" [2043, 2029, 2037]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2037 | 45 | 176 | 51% | 2030 | 19% |
|  |  | E1 | 2071 | 41 | 212 | 46% | 2126 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1998 | 35 | 300 | 44% | 2097 | 23% |
|  |  | P1 | 1991 | 53 | 116 | 50% | 1999 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1720 | 46 | 174 | 45% | 1770 | 18% |
|  |  | P1 | 1744 | 57 | 104 | 52% | 1723 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2029 | 40 | 244 | 44% | 2074 | 18% |
|  |  | E1 | 2037 | 33 | 344 | 46% | 2080 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1986 | 44 | 178 | 48% | 2009 | 24% |
|  |  | E1 | 1993 | 38 | 256 | 51% | 1982 | 20% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1779 | 42 | 204 | 52% | 1760 | 20% |
|  |  | E1 | 1712 | 37 | 262 | 50% | 1712 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2032 | 39 | 230 | 53% | 1998 | 22% |
|  |  | P1 | 2043 | 55 | 116 | 51% | 2034 | 19% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1931 | 33 | 310 | 53% | 1901 | 24% |
|  |  | P1 | 1937 | 53 | 120 | 49% | 1948 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1713 | 53 | 128 | 49% | 1725 | 20% |
|  |  | E1 | 1670 | 41 | 214 | 50% | 1673 | 17% |