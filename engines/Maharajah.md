# Engine: Maharajah

Author: Oleksandr Velykotskyi

Home: https://github.com/Villi14/MaharajahCXX

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-11-21 | 2558<sub>(-49) | 2877<sub>(-1) | 2986<sub>(-26) |  |
| 1.4.1 | 2026-11-17 | 2607<sub>(+47) | 2878<sub>(+11) | 3012<sub>(+60) |  |
| 1.4.0 | 2026-11-15 | 2560<sub>(+162) | 2867<sub>(+141) | 2952<sub>(+49) |  |
| 1.3.2 | 2026-11-11 | 2398 | 2726 | 2903 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-11-21 | 2641<sub>(+11) | 2905<sub>(+12) | 2965<sub>(0) |  |
| 1.4.1 | 2026-11-17 | 2630<sub>(+43) | 2893<sub>(+12) | 2965<sub>(+2) |  |
| 1.4.0 | 2026-11-15 | 2587<sub>(+235) | 2881<sub>(+61) | 2963<sub>(+218) |  |
| 1.3.2 | 2026-11-11 | 2352 | 2820 | 2745 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-11 | 2352 | 2820 | 2745 |  |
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

Generated: 2026-11-30 05:40:28

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.3.2", "1.4.0", "1.4.1", "1.5.0"]
  y-axis "Elo Rating" 2300 --> 3100
  line "E1: STC (8.0+0.08s)" [2398, 2560, 2607, 2558]
  line "E1: LTC (60.0+0.60s)" [2726, 2867, 2878, 2877]
  line "E1: VLTC (2m24s+1.12s)" [2903, 2952, 3012, 2986]
  line "P1: STC (8.0+0.08s)" [2352, 2587, 2630, 2641]
  line "P1: LTC (60.0+0.60s)" [2820, 2881, 2893, 2905]
  line "P1: VLTC (2m24s+1.12s)" [2745, 2963, 2965, 2965]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2965 | 43 | 170 | 57% | 2897 | 38% |
|  |  | E1 | 2986 | 34 | 274 | 54% | 2947 | 35% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2905 | 54 | 108 | 50% | 2898 | 34% |
|  |  | E1 | 2877 | 37 | 252 | 51% | 2866 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2641 | 54 | 116 | 51% | 2628 | 25% |
|  |  | E1 | 2558 | 42 | 192 | 52% | 2543 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3012 | 39 | 208 | 50% | 3012 | 35% |
|  |  | P1 | 2965 | 40 | 198 | 52% | 2948 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2893 | 49 | 138 | 50% | 2890 | 28% |
|  |  | E1 | 2878 | 37 | 244 | 51% | 2870 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2630 | 41 | 192 | 49% | 2634 | 30% |
|  |  | E1 | 2607 | 39 | 228 | 52% | 2588 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2963 | 41 | 178 | 44% | 3017 | 41% |
|  |  | E1 | 2952 | 47 | 148 | 48% | 2978 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2881 | 45 | 160 | 54% | 2846 | 34% |
|  |  | E1 | 2867 | 41 | 198 | 48% | 2885 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2587 | 47 | 152 | 54% | 2543 | 25% |
|  |  | E1 | 2560 | 43 | 184 | 48% | 2576 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2903 | 74 | 64 | 56% | 2808 | 25% |
|  |  | P1 | 2745 | 98 | 40 | 45% | 2660 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2820 | 122 | 36 | 75% | 2390 | 17% |
|  |  | E1 | 2726 | 77 | 62 | 47% | 2757 | 13% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2352 | 82 | 56 | 58% | 2245 | 20% |
|  |  | E1 | 2398 | 69 | 86 | 45% | 2471 | 10% |