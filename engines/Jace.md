# Engine: Jace

Author: Glen Carbon

Home: https://github.com/jsgroby/jace

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.2 | 2026-11-16 | 1715<sub>(+5) | 1997<sub>(+6) | 2070<sub>(+34) |  |
| 1.5.1 | 2026-11-05 | 1710<sub>(+48) | 1991<sub>(+70) | 2036<sub>(+6) |  |
| 1.4 | 2026-10-15 | 1662 | 1921 | 2030 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.2 | 2026-11-16 | 1764<sub>(-13) | 1991<sub>(+6) | 2039<sub>(+10) |  |
| 1.5.1 | 2026-11-05 | 1777<sub>(+71) | 1985<sub>(+50) | 2029<sub>(-14) |  |
| 1.4 | 2026-10-15 | 1706 | 1935 | 2043 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-10-15 | 1706 | 1935 | 2043 |  |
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

Generated: 2026-12-07 06:32:46

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.4", "1.5.1", "1.5.2"]
  y-axis "Elo Rating" 1600 --> 2100
  line "E1: STC (8.0+0.08s)" [1662, 1710, 1715]
  line "E1: LTC (60.0+0.60s)" [1921, 1991, 1997]
  line "E1: VLTC (2m24s+1.12s)" [2030, 2036, 2070]
  line "P1: STC (8.0+0.08s)" [1706, 1777, 1764]
  line "P1: LTC (60.0+0.60s)" [1935, 1985, 1991]
  line "P1: VLTC (2m24s+1.12s)" [2043, 2029, 2039]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2039 | 45 | 176 | 51% | 2030 | 19% |
|  |  | E1 | 2070 | 41 | 212 | 46% | 2125 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1997 | 35 | 300 | 44% | 2095 | 23% |
|  |  | P1 | 1991 | 53 | 116 | 50% | 1999 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1715 | 45 | 178 | 45% | 1766 | 20% |
|  |  | P1 | 1764 | 55 | 112 | 54% | 1724 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2029 | 40 | 244 | 44% | 2074 | 18% |
|  |  | E1 | 2036 | 33 | 344 | 46% | 2079 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1985 | 44 | 178 | 48% | 2009 | 24% |
|  |  | E1 | 1991 | 38 | 256 | 51% | 1980 | 20% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1777 | 42 | 204 | 52% | 1759 | 20% |
|  |  | E1 | 1710 | 37 | 262 | 50% | 1710 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2030 | 39 | 230 | 53% | 1997 | 22% |
|  |  | P1 | 2043 | 55 | 116 | 51% | 2034 | 19% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1921 | 33 | 318 | 52% | 1901 | 24% |
|  |  | P1 | 1935 | 51 | 128 | 49% | 1945 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1706 | 52 | 132 | 48% | 1725 | 19% |
|  |  | E1 | 1662 | 41 | 218 | 49% | 1674 | 17% |