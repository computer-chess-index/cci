# Engine: RuthIron

Author: Emre Kalkan

Home: https://github.com/themreKalkan/RuthIron

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 21.9.6.7 | 2026-02-28 | 2358<sub>(+583) | 2712<sub>(+618) | 2826<sub>(+608) |  |
| 18.9.9 | 2026-01-16 | 1775 | 2094 | 2218 | Loses on time |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 21.9.6.7 | 2026-02-28 | 2390<sub>(+608) | 2741<sub>(+570) | 2849<sub>(+651) |  |
| 18.9.9 | 2026-01-16 | 1782 | 2171 | 2198 | Loses on time |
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

Generated: 2026-12-03 05:43:57

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["18.9.9", "21.9.6.7"]
  y-axis "Elo Rating" 1700 --> 2900
  line "E1: STC (8.0+0.08s)" [1775, 2358]
  line "E1: LTC (60.0+0.60s)" [2094, 2712]
  line "E1: VLTC (2m24s+1.12s)" [2218, 2826]
  line "P1: STC (8.0+0.08s)" [1782, 2390]
  line "P1: LTC (60.0+0.60s)" [2171, 2741]
  line "P1: VLTC (2m24s+1.12s)" [2198, 2849]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 21.9.6.7 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2826 | 29 | 394 | 50% | 2812 | 33% |
|  |  | T1 | 2861 | 24 | 534 | 50% | 2861 | 41% |
|  |  | P1 | 2849 | 31 | 328 | 49% | 2874 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2712 | 27 | 472 | 49% | 2703 | 30% |
|  |  | T1 | 2754 | 24 | 564 | 50% | 2758 | 38% |
|  |  | P1 | 2741 | 33 | 308 | 51% | 2730 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2358 | 29 | 398 | 47% | 2390 | 31% |
|  |  | T1 | 2415 | 23 | 686 | 49% | 2433 | 28% |
|  |  | P1 | 2390 | 32 | 322 | 48% | 2426 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 18.9.9 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2198 | 63 | 96 | 49% | 2188 | 21% |
|  |  | E1 | 2218 | 59 | 106 | 48% | 2241 | 19% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2171 | 52 | 134 | 47% | 2202 | 25% |
|  |  | E1 | 2094 | 43 | 194 | 45% | 2157 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1782 | 51 | 146 | 47% | 1832 | 18% |
|  |  | E1 | 1775 | 52 | 132 | 43% | 1859 | 27% |