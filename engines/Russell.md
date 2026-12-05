# Engine: Russell

Author: Dominic Fuentes

Home: https://github.com/stup1d1y-0bv10us/russell

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-11-05 | 1605<sub>(+186) | 1829<sub>(+108) | 1974<sub>(+150) |  |
| 1.9 | 2026-10-30 | 1419<sub>(+74) | 1721<sub>(+47) | 1824<sub>(+64) |  |
| 1.8 | 2026-10-23 | 1345<sub>(+27) | 1674<sub>(+9) | 1760<sub>(+2) |  |
| 1.7 | 2026-10-16 | 1318<sub>(-75) | 1665<sub>(-8) | 1758<sub>(-21) |  |
| 1.4 | 2026-10-06 | 1393 | 1673 | 1779 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-11-05 | 1554<sub>(+132) | 1902<sub>(+52) | 1974<sub>(+77) |  |
| 1.9 | 2026-10-30 | 1422<sub>(+29) | 1850<sub>(+173) | 1897<sub>(+14) |  |
| 1.8 | 2026-10-23 | 1393<sub>(+39) | 1677<sub>(-58) | 1883<sub>(+27) |  |
| 1.7 | 2026-10-16 | 1354<sub>(-82) | 1735<sub>(+92) | 1856<sub>(-34) |  |
| 1.4 | 2026-10-06 | 1436 | 1643 | 1890 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-10-06 | 1436 | 1643 | 1890 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Russell+<version>&body=###%20Engine%20name%0ARussell%0A%0A###%20Version%0A2.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-05 05:43:09

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.4", "1.7", "1.8", "1.9", "2.0"]
  y-axis "Elo Rating" 1300 --> 2000
  line "E1: STC (8.0+0.08s)" [1393, 1318, 1345, 1419, 1605]
  line "E1: LTC (60.0+0.60s)" [1673, 1665, 1674, 1721, 1829]
  line "E1: VLTC (2m24s+1.12s)" [1779, 1758, 1760, 1824, 1974]
  line "P1: STC (8.0+0.08s)" [1436, 1354, 1393, 1422, 1554]
  line "P1: LTC (60.0+0.60s)" [1643, 1735, 1677, 1850, 1902]
  line "P1: VLTC (2m24s+1.12s)" [1890, 1856, 1883, 1897, 1974]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1974 | 39 | 204 | 53% | 1943 | 38% |
|  |  | E1 | 1974 | 35 | 266 | 50% | 1978 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1902 | 41 | 184 | 51% | 1893 | 35% |
|  |  | E1 | 1829 | 31 | 312 | 51% | 1824 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1605 | 32 | 330 | 52% | 1588 | 32% |
|  |  | P1 | 1554 | 34 | 262 | 55% | 1508 | 40% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1897 | 46 | 152 | 55% | 1852 | 32% |
|  |  | E1 | 1824 | 36 | 256 | 50% | 1827 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1850 | 40 | 200 | 48% | 1881 | 33% |
|  |  | E1 | 1721 | 33 | 304 | 52% | 1704 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1422 | 41 | 202 | 55% | 1373 | 33% |
|  |  | E1 | 1419 | 35 | 272 | 49% | 1424 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.8 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1760 | 37 | 232 | 51% | 1774 | 36% |
|  |  | P1 | 1883 | 55 | 108 | 53% | 1856 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1677 | 48 | 148 | 51% | 1705 | 30% |
|  |  | E1 | 1674 | 38 | 224 | 49% | 1685 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1393 | 56 | 100 | 50% | 1392 | 32% |
|  |  | E1 | 1345 | 39 | 214 | 52% | 1328 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.7 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1856 | 53 | 120 | 43% | 1939 | 31% |
|  |  | E1 | 1758 | 39 | 214 | 49% | 1767 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1735 | 54 | 108 | 51% | 1724 | 31% |
|  |  | E1 | 1665 | 40 | 208 | 52% | 1654 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1354 | 50 | 140 | 50% | 1377 | 25% |
|  |  | E1 | 1318 | 40 | 204 | 53% | 1296 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1890 | 50 | 144 | 55% | 1831 | 26% |
|  |  | E1 | 1779 | 39 | 222 | 55% | 1727 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1643 | 59 | 120 | 69% | 1354 | 25% |
|  |  | E1 | 1673 | 41 | 210 | 57% | 1565 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1436 | 54 | 128 | 44% | 1554 | 27% |
|  |  | E1 | 1393 | 45 | 168 | 53% | 1373 | 30% |