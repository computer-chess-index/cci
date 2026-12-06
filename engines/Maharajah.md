# Engine: Maharajah

Author: Oleksandr Velykotskyi

Home: https://github.com/Villi14/MaharajahCXX

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-11-21 | 2514<sub>(-43) | 2835<sub>(+7) | 2935<sub>(-16) |  |
| 1.4.1 | 2026-11-17 | 2557<sub>(+50) | 2828<sub>(+11) | 2951<sub>(+46) |  |
| 1.4.0 | 2026-11-15 | 2507<sub>(+158) | 2817<sub>(+143) | 2905<sub>(+54) |  |
| 1.3.2 | 2026-11-11 | 2349 | 2674 | 2851 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-11-21 | 2626<sub>(+26) | 2903<sub>(+27) | 2957<sub>(-6) |  |
| 1.4.1 | 2026-11-17 | 2600<sub>(+19) | 2876<sub>(-2) | 2963<sub>(+5) |  |
| 1.4.0 | 2026-11-15 | 2581<sub>(+232) | 2878<sub>(+69) | 2958<sub>(+222) |  |
| 1.3.2 | 2026-11-11 | 2349 | 2809 | 2736 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-11 | 2349 | 2809 | 2736 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Maharajah+<version>&body=###%20Engine%20name%0AMaharajah%0A%0A###%20Version%0A1.5.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 09:19:14

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.3.2", "1.4.0", "1.4.1", "1.5.0"]
  y-axis "Elo Rating" 2300 --> 3000
  line "E1: STC (8.0+0.08s)" [2349, 2507, 2557, 2514]
  line "E1: LTC (60.0+0.60s)" [2674, 2817, 2828, 2835]
  line "E1: VLTC (2m24s+1.12s)" [2851, 2905, 2951, 2935]
  line "P1: STC (8.0+0.08s)" [2349, 2581, 2600, 2626]
  line "P1: LTC (60.0+0.60s)" [2809, 2878, 2876, 2903]
  line "P1: VLTC (2m24s+1.12s)" [2736, 2958, 2963, 2957]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2957 | 40 | 198 | 56% | 2903 | 38% |
|  |  | E1 | 2935 | 32 | 306 | 53% | 2903 | 35% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2835 | 31 | 348 | 51% | 2826 | 27% |
|  |  | P1 | 2903 | 47 | 148 | 51% | 2894 | 32% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2514 | 38 | 238 | 52% | 2493 | 27% |
|  |  | P1 | 2626 | 49 | 136 | 50% | 2623 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2963 | 40 | 202 | 52% | 2943 | 31% |
|  |  | E1 | 2951 | 37 | 236 | 49% | 2961 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2876 | 45 | 162 | 49% | 2884 | 28% |
|  |  | E1 | 2828 | 36 | 248 | 51% | 2822 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2600 | 38 | 224 | 47% | 2630 | 29% |
|  |  | E1 | 2557 | 39 | 228 | 52% | 2538 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2958 | 41 | 178 | 44% | 3013 | 41% |
|  |  | E1 | 2905 | 47 | 148 | 48% | 2930 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2817 | 41 | 198 | 48% | 2835 | 30% |
|  |  | P1 | 2878 | 45 | 160 | 54% | 2843 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2507 | 43 | 184 | 48% | 2525 | 28% |
|  |  | P1 | 2581 | 47 | 152 | 54% | 2538 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2736 | 98 | 40 | 45% | 2653 | 25% |
|  |  | E1 | 2851 | 74 | 64 | 56% | 2758 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2809 | 122 | 36 | 75% | 2381 | 17% |
|  |  | E1 | 2674 | 77 | 62 | 47% | 2705 | 13% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2349 | 82 | 56 | 58% | 2242 | 20% |
|  |  | E1 | 2349 | 69 | 86 | 45% | 2422 | 10% |