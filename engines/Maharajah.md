# Engine: Maharajah

Author: Oleksandr Velykotskyi

Home: https://github.com/Villi14/MaharajahCXX

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-11-21 | 2516<sub>(-42) | 2838<sub>(+7) | 2935<sub>(-17) |  |
| 1.4.1 | 2026-11-17 | 2558<sub>(+48) | 2831<sub>(+12) | 2952<sub>(+45) |  |
| 1.4.0 | 2026-11-15 | 2510<sub>(+160) | 2819<sub>(+142) | 2907<sub>(+53) |  |
| 1.3.2 | 2026-11-11 | 2350 | 2677 | 2854 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-11-21 | 2633<sub>(+19) | 2907<sub>(+27) | 2966<sub>(-1) |  |
| 1.4.1 | 2026-11-17 | 2614<sub>(+27) | 2880<sub>(-4) | 2967<sub>(+4) |  |
| 1.4.0 | 2026-11-15 | 2587<sub>(+233) | 2884<sub>(+71) | 2963<sub>(+221) |  |
| 1.3.2 | 2026-11-11 | 2354 | 2813 | 2742 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-11 | 2354 | 2813 | 2742 |  |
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

Generated: 2026-12-05 05:40:42

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.3.2", "1.4.0", "1.4.1", "1.5.0"]
  y-axis "Elo Rating" 2300 --> 3000
  line "E1: STC (8.0+0.08s)" [2350, 2510, 2558, 2516]
  line "E1: LTC (60.0+0.60s)" [2677, 2819, 2831, 2838]
  line "E1: VLTC (2m24s+1.12s)" [2854, 2907, 2952, 2935]
  line "P1: STC (8.0+0.08s)" [2354, 2587, 2614, 2633]
  line "P1: LTC (60.0+0.60s)" [2813, 2884, 2880, 2907]
  line "P1: VLTC (2m24s+1.12s)" [2742, 2963, 2967, 2966]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2935 | 33 | 298 | 53% | 2903 | 35% |
|  |  | P1 | 2966 | 40 | 194 | 56% | 2907 | 38% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2907 | 47 | 148 | 51% | 2898 | 32% |
|  |  | E1 | 2838 | 31 | 348 | 51% | 2827 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2633 | 49 | 136 | 50% | 2630 | 27% |
|  |  | E1 | 2516 | 38 | 238 | 52% | 2496 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2967 | 40 | 202 | 52% | 2947 | 31% |
|  |  | E1 | 2952 | 37 | 236 | 49% | 2962 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2880 | 45 | 162 | 49% | 2888 | 28% |
|  |  | E1 | 2831 | 36 | 248 | 51% | 2823 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2614 | 39 | 220 | 48% | 2637 | 29% |
|  |  | E1 | 2558 | 39 | 228 | 52% | 2539 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2907 | 47 | 148 | 48% | 2932 | 34% |
|  |  | P1 | 2963 | 41 | 178 | 44% | 3017 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2884 | 45 | 160 | 54% | 2849 | 34% |
|  |  | E1 | 2819 | 41 | 198 | 48% | 2836 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2587 | 47 | 152 | 54% | 2545 | 25% |
|  |  | E1 | 2510 | 43 | 184 | 48% | 2527 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2742 | 98 | 40 | 45% | 2658 | 25% |
|  |  | E1 | 2854 | 74 | 64 | 56% | 2759 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2813 | 122 | 36 | 75% | 2385 | 17% |
|  |  | E1 | 2677 | 77 | 62 | 47% | 2708 | 13% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2354 | 82 | 56 | 58% | 2248 | 20% |
|  |  | E1 | 2350 | 69 | 86 | 45% | 2425 | 10% |