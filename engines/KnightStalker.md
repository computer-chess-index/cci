# Engine: KnightStalker

Author: Ted Summers

Home: https://github.com/tedsummers/KnightStalker

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-11-26 | 1859<sub>(+103) | 2117<sub>(+124) | 2163<sub>(+127) |  |
| 2.5.0 | 2026-11-24 | 1756<sub>(+341) | 1993<sub>(+293) | 2036<sub>(+284) |  |
| 1.1.0 | 2026-11-15 | 1415 | 1700 | 1752 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-11-26 | 1879<sub>(+86) | 2066<sub>(+108) | 2215<sub>(+108) |  |
| 2.5.0 | 2026-11-24 | 1793<sub>(+324) | 1958<sub>(+285) | 2107<sub>(+384) |  |
| 1.1.0 | 2026-11-15 | 1469 | 1673 | 1723 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-15 | 1469 | 1673 | 1723 |  |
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

Generated: 2026-12-06 09:12:08

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.1.0", "2.5.0", "3.0.0"]
  y-axis "Elo Rating" 1400 --> 2300
  line "E1: STC (8.0+0.08s)" [1415, 1756, 1859]
  line "E1: LTC (60.0+0.60s)" [1700, 1993, 2117]
  line "E1: VLTC (2m24s+1.12s)" [1752, 2036, 2163]
  line "P1: STC (8.0+0.08s)" [1469, 1793, 1879]
  line "P1: LTC (60.0+0.60s)" [1673, 1958, 2066]
  line "P1: VLTC (2m24s+1.12s)" [1723, 2107, 2215]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2163 | 39 | 220 | 51% | 2149 | 30% |
|  |  | P1 | 2215 | 53 | 124 | 53% | 2187 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2066 | 48 | 148 | 52% | 2049 | 26% |
|  |  | E1 | 2117 | 38 | 230 | 50% | 2111 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1879 | 39 | 220 | 48% | 1895 | 28% |
|  |  | E1 | 1859 | 39 | 240 | 52% | 1843 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2107 | 55 | 108 | 56% | 2056 | 30% |
|  |  | E1 | 2036 | 39 | 226 | 53% | 2010 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1958 | 51 | 140 | 51% | 1944 | 20% |
|  |  | E1 | 1993 | 43 | 182 | 54% | 1955 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1793 | 57 | 114 | 55% | 1740 | 15% |
|  |  | E1 | 1756 | 43 | 192 | 48% | 1769 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1723 | 55 | 118 | 45% | 1787 | 24% |
|  |  | E1 | 1752 | 43 | 192 | 51% | 1763 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1673 | 48 | 148 | 51% | 1666 | 26% |
|  |  | E1 | 1700 | 46 | 180 | 48% | 1747 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1469 | 50 | 148 | 43% | 1600 | 24% |
|  |  | E1 | 1415 | 44 | 196 | 46% | 1485 | 20% |