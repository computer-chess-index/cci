# Engine: Maharajah

Author: Oleksandr Velykotskyi

Home: https://github.com/Villi14/MaharajahCXX

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-11-21 | 2556<sub>(-47) | 2888<sub>(+14) | 2978<sub>(-20) |  |
| 1.4.1 | 2026-11-17 | 2603<sub>(+49) | 2874<sub>(+11) | 2998<sub>(+48) |  |
| 1.4.0 | 2026-11-15 | 2554<sub>(+158) | 2863<sub>(+141) | 2950<sub>(+53) |  |
| 1.3.2 | 2026-11-11 | 2396 | 2722 | 2897 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-11-21 | 2630<sub>(+3) | 2903<sub>(+26) | 2965<sub>(+4) |  |
| 1.4.1 | 2026-11-17 | 2627<sub>(+43) | 2877<sub>(-4) | 2961<sub>(+2) |  |
| 1.4.0 | 2026-11-15 | 2584<sub>(+232) | 2881<sub>(+65) | 2959<sub>(+218) |  |
| 1.3.2 | 2026-11-11 | 2352 | 2816 | 2741 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-11 | 2352 | 2816 | 2741 |  |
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

Generated: 2026-12-03 05:41:10

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.3.2", "1.4.0", "1.4.1", "1.5.0"]
  y-axis "Elo Rating" 2300 --> 3000
  line "E1: STC (8.0+0.08s)" [2396, 2554, 2603, 2556]
  line "E1: LTC (60.0+0.60s)" [2722, 2863, 2874, 2888]
  line "E1: VLTC (2m24s+1.12s)" [2897, 2950, 2998, 2978]
  line "P1: STC (8.0+0.08s)" [2352, 2584, 2627, 2630]
  line "P1: LTC (60.0+0.60s)" [2816, 2881, 2877, 2903]
  line "P1: VLTC (2m24s+1.12s)" [2741, 2959, 2961, 2965]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2965 | 41 | 190 | 57% | 2903 | 38% |
|  |  | E1 | 2978 | 33 | 294 | 53% | 2947 | 35% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2903 | 48 | 140 | 51% | 2894 | 33% |
|  |  | E1 | 2888 | 33 | 312 | 52% | 2867 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2630 | 52 | 128 | 50% | 2626 | 24% |
|  |  | E1 | 2556 | 38 | 230 | 52% | 2539 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2998 | 37 | 232 | 49% | 3008 | 34% |
|  |  | P1 | 2961 | 40 | 198 | 52% | 2944 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2877 | 47 | 146 | 49% | 2886 | 28% |
|  |  | E1 | 2874 | 37 | 244 | 51% | 2867 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2627 | 40 | 208 | 50% | 2631 | 30% |
|  |  | E1 | 2603 | 39 | 228 | 52% | 2584 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2959 | 41 | 178 | 44% | 3015 | 41% |
|  |  | E1 | 2950 | 47 | 148 | 48% | 2975 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2881 | 45 | 160 | 54% | 2844 | 34% |
|  |  | E1 | 2863 | 41 | 198 | 48% | 2881 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2584 | 47 | 152 | 54% | 2542 | 25% |
|  |  | E1 | 2554 | 43 | 184 | 48% | 2572 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2897 | 74 | 64 | 56% | 2804 | 25% |
|  |  | P1 | 2741 | 98 | 40 | 45% | 2654 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2816 | 122 | 36 | 75% | 2387 | 17% |
|  |  | E1 | 2722 | 77 | 62 | 47% | 2753 | 13% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2352 | 82 | 56 | 58% | 2245 | 20% |
|  |  | E1 | 2396 | 69 | 86 | 45% | 2469 | 10% |