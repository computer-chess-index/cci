# Engine: RuthIron

Author: Emre Kalkan

Home: https://github.com/themreKalkan/RuthIron

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 21.9.6.7 | 2026-02-28 | 2358<sub>(+588) | 2712<sub>(+617) | 2828<sub>(+611) |  |
| 18.9.9 | 2026-01-16 | 1770 | 2095 | 2217 | Loses on time |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 21.9.6.7 | 2026-02-28 | 2390<sub>(+608) | 2747<sub>(+567) | 2849<sub>(+650) |  |
| 18.9.9 | 2026-01-16 | 1782 | 2180 | 2199 | Loses on time |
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

Generated: 2026-12-04 05:43:23

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["18.9.9", "21.9.6.7"]
  y-axis "Elo Rating" 1700 --> 2900
  line "E1: STC (8.0+0.08s)" [1770, 2358]
  line "E1: LTC (60.0+0.60s)" [2095, 2712]
  line "E1: VLTC (2m24s+1.12s)" [2217, 2828]
  line "P1: STC (8.0+0.08s)" [1782, 2390]
  line "P1: LTC (60.0+0.60s)" [2180, 2747]
  line "P1: VLTC (2m24s+1.12s)" [2199, 2849]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 21.9.6.7 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2849 | 31 | 332 | 49% | 2876 | 43% |
|  |  | E1 | 2828 | 29 | 406 | 50% | 2813 | 33% |
|  |  | T1 | 2861 | 24 | 534 | 50% | 2861 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2712 | 27 | 476 | 49% | 2703 | 30% |
|  |  | T1 | 2754 | 24 | 564 | 50% | 2758 | 38% |
|  |  | P1 | 2747 | 32 | 320 | 51% | 2732 | 35% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2358 | 29 | 398 | 47% | 2390 | 31% |
|  |  | T1 | 2415 | 23 | 686 | 49% | 2433 | 28% |
|  |  | P1 | 2390 | 32 | 322 | 48% | 2426 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 18.9.9 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2199 | 63 | 96 | 49% | 2190 | 21% |
|  |  | E1 | 2217 | 59 | 106 | 48% | 2240 | 19% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2180 | 51 | 138 | 48% | 2203 | 24% |
|  |  | E1 | 2095 | 43 | 198 | 45% | 2156 | 22% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1782 | 51 | 146 | 47% | 1832 | 18% |
|  |  | E1 | 1770 | 51 | 134 | 43% | 1859 | 27% |