# Engine: KnightStalker

Author: Ted Summers

Home: https://github.com/tedsummers/KnightStalker

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-11-26 | 1859<sub>(+101) | 2113<sub>(+119) | 2161<sub>(+124) |  |
| 2.5.0 | 2026-11-24 | 1758<sub>(+339) | 1994<sub>(+292) | 2037<sub>(+283) |  |
| 1.1.0 | 2026-11-15 | 1419 | 1702 | 1754 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-11-26 | 1885<sub>(+89) | 2072<sub>(+108) | 2222<sub>(+108) |  |
| 2.5.0 | 2026-11-24 | 1796<sub>(+322) | 1964<sub>(+286) | 2114<sub>(+387) |  |
| 1.1.0 | 2026-11-15 | 1474 | 1678 | 1727 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-15 | 1474 | 1678 | 1727 |  |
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

Generated: 2026-12-07 06:38:14

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.1.0", "2.5.0", "3.0.0"]
  y-axis "Elo Rating" 1400 --> 2300
  line "E1: STC (8.0+0.08s)" [1419, 1758, 1859]
  line "E1: LTC (60.0+0.60s)" [1702, 1994, 2113]
  line "E1: VLTC (2m24s+1.12s)" [1754, 2037, 2161]
  line "P1: STC (8.0+0.08s)" [1474, 1796, 1885]
  line "P1: LTC (60.0+0.60s)" [1678, 1964, 2072]
  line "P1: VLTC (2m24s+1.12s)" [1727, 2114, 2222]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2222 | 53 | 124 | 53% | 2194 | 25% |
|  |  | E1 | 2161 | 39 | 224 | 51% | 2151 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2072 | 48 | 148 | 52% | 2056 | 26% |
|  |  | E1 | 2113 | 38 | 238 | 50% | 2111 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1885 | 39 | 220 | 48% | 1901 | 28% |
|  |  | E1 | 1859 | 39 | 240 | 52% | 1843 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2037 | 39 | 226 | 53% | 2013 | 28% |
|  |  | P1 | 2114 | 55 | 108 | 56% | 2063 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1964 | 51 | 140 | 51% | 1949 | 20% |
|  |  | E1 | 1994 | 43 | 182 | 54% | 1956 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1796 | 57 | 114 | 55% | 1744 | 15% |
|  |  | E1 | 1758 | 43 | 192 | 48% | 1770 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1727 | 55 | 118 | 45% | 1793 | 24% |
|  |  | E1 | 1754 | 43 | 192 | 51% | 1764 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1678 | 48 | 148 | 51% | 1670 | 26% |
|  |  | E1 | 1702 | 46 | 180 | 48% | 1750 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1474 | 50 | 148 | 43% | 1605 | 24% |
|  |  | E1 | 1419 | 44 | 196 | 46% | 1488 | 20% |