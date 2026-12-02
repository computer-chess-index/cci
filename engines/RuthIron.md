# Engine: RuthIron

Author: Emre Kalkan

Home: https://github.com/themreKalkan/RuthIron

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 21.9.6.7 | 2026-02-28 | 2360<sub>(+593) | 2715<sub>(+608) | 2830<sub>(+612) |  |
| 18.9.9 | 2026-01-16 | 1767 | 2107 | 2218 | Loses on time |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 21.9.6.7 | 2026-02-28 | 2387<sub>(+612) | 2738<sub>(+571) | 2846<sub>(+656) |  |
| 18.9.9 | 2026-01-16 | 1775 | 2167 | 2190 | Loses on time |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 21.9.6.7 | 2026-02-28 | 2415 | 2754 | 2861 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+RuthIron+<version>&body=###%20Engine%20name%0ARuthIron%0A%0A###%20Version%0A21.9.6.7" target="_blank">Submit new version</a>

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

Generated: 2026-12-02 05:43:17

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["18.9.9", "21.9.6.7"]
  y-axis "Elo Rating" 1700 --> 2900
  line "E1: STC (8.0+0.08s)" [1767, 2360]
  line "E1: LTC (60.0+0.60s)" [2107, 2715]
  line "E1: VLTC (2m24s+1.12s)" [2218, 2830]
  line "P1: STC (8.0+0.08s)" [1775, 2387]
  line "P1: LTC (60.0+0.60s)" [2167, 2738]
  line "P1: VLTC (2m24s+1.12s)" [2190, 2846]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 21.9.6.7 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2830 | 29 | 394 | 50% | 2816 | 33% |
|  |  | T1 | 2861 | 24 | 534 | 50% | 2861 | 41% |
|  |  | P1 | 2846 | 31 | 328 | 49% | 2871 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2754 | 24 | 564 | 50% | 2758 | 38% |
|  |  | P1 | 2738 | 33 | 308 | 51% | 2727 | 34% |
|  |  | E1 | 2715 | 27 | 472 | 49% | 2705 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2415 | 23 | 686 | 49% | 2433 | 28% |
|  |  | P1 | 2387 | 32 | 318 | 47% | 2423 | 33% |
|  |  | E1 | 2360 | 29 | 394 | 47% | 2391 | 31% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 18.9.9 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2190 | 64 | 92 | 48% | 2187 | 21% |
|  |  | E1 | 2218 | 59 | 106 | 48% | 2242 | 19% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2167 | 55 | 122 | 47% | 2202 | 22% |
|  |  | E1 | 2107 | 44 | 186 | 47% | 2160 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1775 | 51 | 142 | 46% | 1829 | 18% |
|  |  | E1 | 1767 | 52 | 128 | 42% | 1860 | 28% |