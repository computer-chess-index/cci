# Engine: KnightStalker

Author: Ted Summers

Home: https://github.com/tedsummers/KnightStalker

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-11-26 | 1862<sub>(+103) | 2122<sub>(+127) | 2164<sub>(+125) |  |
| 2.5.0 | 2026-11-24 | 1759<sub>(+341) | 1995<sub>(+293) | 2039<sub>(+284) |  |
| 1.1.0 | 2026-11-15 | 1418 | 1702 | 1755 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.0.0 | 2026-11-26 | 1883<sub>(+85) | 2072<sub>(+114) | 2221<sub>(+107) |  |
| 2.5.0 | 2026-11-24 | 1798<sub>(+321) | 1958<sub>(+280) | 2114<sub>(+386) |  |
| 1.1.0 | 2026-11-15 | 1477 | 1678 | 1728 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-15 | 1477 | 1678 | 1728 |  |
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

Generated: 2026-12-05 05:39:43

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.1.0", "2.5.0", "3.0.0"]
  y-axis "Elo Rating" 1400 --> 2300
  line "E1: STC (8.0+0.08s)" [1418, 1759, 1862]
  line "E1: LTC (60.0+0.60s)" [1702, 1995, 2122]
  line "E1: VLTC (2m24s+1.12s)" [1755, 2039, 2164]
  line "P1: STC (8.0+0.08s)" [1477, 1798, 1883]
  line "P1: LTC (60.0+0.60s)" [1678, 1958, 2072]
  line "P1: VLTC (2m24s+1.12s)" [1728, 2114, 2221]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2221 | 52 | 124 | 53% | 2194 | 25% |
|  |  | E1 | 2164 | 39 | 220 | 51% | 2151 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2072 | 48 | 144 | 52% | 2056 | 27% |
|  |  | E1 | 2122 | 39 | 226 | 51% | 2113 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1862 | 39 | 240 | 52% | 1845 | 20% |
|  |  | P1 | 1883 | 39 | 216 | 48% | 1902 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2114 | 55 | 108 | 56% | 2061 | 30% |
|  |  | E1 | 2039 | 39 | 226 | 53% | 2013 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1958 | 51 | 136 | 51% | 1951 | 21% |
|  |  | E1 | 1995 | 43 | 182 | 54% | 1958 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1798 | 57 | 114 | 55% | 1747 | 15% |
|  |  | E1 | 1759 | 43 | 192 | 48% | 1771 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 1755 | 43 | 192 | 51% | 1766 | 20% |
|  |  | P1 | 1728 | 55 | 118 | 45% | 1794 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 1702 | 46 | 180 | 48% | 1750 | 19% |
|  |  | P1 | 1678 | 48 | 148 | 51% | 1671 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1477 | 50 | 148 | 43% | 1607 | 24% |
|  |  | E1 | 1418 | 44 | 196 | 46% | 1488 | 20% |