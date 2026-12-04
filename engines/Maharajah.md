# Engine: Maharajah

Author: Oleksandr Velykotskyi

Home: https://github.com/Villi14/MaharajahCXX

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-11-21 | 2558<sub>(-46) | 2886<sub>(+10) | 2979<sub>(-19) |  |
| 1.4.1 | 2026-11-17 | 2604<sub>(+48) | 2876<sub>(+13) | 2998<sub>(+47) |  |
| 1.4.0 | 2026-11-15 | 2556<sub>(+160) | 2863<sub>(+141) | 2951<sub>(+53) |  |
| 1.3.2 | 2026-11-11 | 2396 | 2722 | 2898 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-11-21 | 2630<sub>(+12) | 2905<sub>(+36) | 2963<sub>(-3) |  |
| 1.4.1 | 2026-11-17 | 2618<sub>(+33) | 2869<sub>(-12) | 2966<sub>(+5) |  |
| 1.4.0 | 2026-11-15 | 2585<sub>(+233) | 2881<sub>(+68) | 2961<sub>(+220) |  |
| 1.3.2 | 2026-11-11 | 2352 | 2813 | 2741 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-11 | 2352 | 2813 | 2741 |  |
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

Generated: 2026-12-04 05:40:39

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.3.2", "1.4.0", "1.4.1", "1.5.0"]
  y-axis "Elo Rating" 2300 --> 3000
  line "E1: STC (8.0+0.08s)" [2396, 2556, 2604, 2558]
  line "E1: LTC (60.0+0.60s)" [2722, 2863, 2876, 2886]
  line "E1: VLTC (2m24s+1.12s)" [2898, 2951, 2998, 2979]
  line "P1: STC (8.0+0.08s)" [2352, 2585, 2618, 2630]
  line "P1: LTC (60.0+0.60s)" [2813, 2881, 2869, 2905]
  line "P1: VLTC (2m24s+1.12s)" [2741, 2961, 2966, 2963]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2963 | 40 | 194 | 56% | 2905 | 38% |
|  |  | E1 | 2979 | 33 | 298 | 53% | 2948 | 35% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2905 | 46 | 148 | 51% | 2897 | 32% |
|  |  | E1 | 2886 | 32 | 340 | 51% | 2871 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2630 | 51 | 132 | 50% | 2627 | 25% |
|  |  | E1 | 2558 | 38 | 234 | 52% | 2539 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2998 | 37 | 236 | 49% | 3008 | 34% |
|  |  | P1 | 2966 | 40 | 202 | 52% | 2946 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2876 | 37 | 244 | 51% | 2867 | 31% |
|  |  | P1 | 2869 | 47 | 150 | 48% | 2888 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2618 | 39 | 216 | 48% | 2633 | 29% |
|  |  | E1 | 2604 | 39 | 228 | 52% | 2585 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2961 | 41 | 178 | 44% | 3015 | 41% |
|  |  | E1 | 2951 | 47 | 148 | 48% | 2977 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2881 | 45 | 160 | 54% | 2846 | 34% |
|  |  | E1 | 2863 | 41 | 198 | 48% | 2881 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2585 | 47 | 152 | 54% | 2542 | 25% |
|  |  | E1 | 2556 | 43 | 184 | 48% | 2573 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2898 | 74 | 64 | 56% | 2804 | 25% |
|  |  | P1 | 2741 | 98 | 40 | 45% | 2655 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2722 | 77 | 62 | 47% | 2753 | 13% |
|  |  | P1 | 2813 | 122 | 36 | 75% | 2385 | 17% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2352 | 82 | 56 | 58% | 2245 | 20% |
|  |  | E1 | 2396 | 69 | 86 | 45% | 2469 | 10% |