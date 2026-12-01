# Engine: Maharajah

Author: Oleksandr Velykotskyi

Home: https://github.com/Villi14/MaharajahCXX

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-11-21 | 2560<sub>(-47) | 2884<sub>(+6) | 2985<sub>(-16) |  |
| 1.4.1 | 2026-11-17 | 2607<sub>(+49) | 2878<sub>(+11) | 3001<sub>(+47) |  |
| 1.4.0 | 2026-11-15 | 2558<sub>(+159) | 2867<sub>(+141) | 2954<sub>(+53) |  |
| 1.3.2 | 2026-11-11 | 2399 | 2726 | 2901 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-11-21 | 2642<sub>(+8) | 2903<sub>(+15) | 2965<sub>(+3) |  |
| 1.4.1 | 2026-11-17 | 2634<sub>(+49) | 2888<sub>(+7) | 2962<sub>(+1) |  |
| 1.4.0 | 2026-11-15 | 2585<sub>(+236) | 2881<sub>(+64) | 2961<sub>(+218) |  |
| 1.3.2 | 2026-11-11 | 2349 | 2817 | 2743 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-11 | 2349 | 2817 | 2743 |  |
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

Generated: 2026-12-01 05:40:35

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.3.2", "1.4.0", "1.4.1", "1.5.0"]
  y-axis "Elo Rating" 2300 --> 3100
  line "E1: STC (8.0+0.08s)" [2399, 2558, 2607, 2560]
  line "E1: LTC (60.0+0.60s)" [2726, 2867, 2878, 2884]
  line "E1: VLTC (2m24s+1.12s)" [2901, 2954, 3001, 2985]
  line "P1: STC (8.0+0.08s)" [2349, 2585, 2634, 2642]
  line "P1: LTC (60.0+0.60s)" [2817, 2881, 2888, 2903]
  line "P1: VLTC (2m24s+1.12s)" [2743, 2961, 2962, 2965]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2965 | 41 | 186 | 57% | 2903 | 38% |
|  |  | E1 | 2985 | 33 | 286 | 54% | 2950 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2903 | 52 | 120 | 50% | 2896 | 33% |
|  |  | E1 | 2884 | 36 | 264 | 52% | 2866 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2642 | 53 | 120 | 52% | 2626 | 25% |
|  |  | E1 | 2560 | 40 | 210 | 52% | 2543 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2962 | 40 | 198 | 52% | 2946 | 31% |
|  |  | E1 | 3001 | 37 | 228 | 49% | 3012 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2888 | 48 | 142 | 50% | 2888 | 28% |
|  |  | E1 | 2878 | 37 | 244 | 51% | 2871 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2634 | 41 | 196 | 50% | 2631 | 30% |
|  |  | E1 | 2607 | 39 | 228 | 52% | 2588 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2961 | 41 | 178 | 44% | 3016 | 41% |
|  |  | E1 | 2954 | 47 | 148 | 48% | 2979 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2881 | 45 | 160 | 54% | 2846 | 34% |
|  |  | E1 | 2867 | 41 | 198 | 48% | 2885 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2585 | 47 | 152 | 54% | 2542 | 25% |
|  |  | E1 | 2558 | 43 | 184 | 48% | 2576 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2743 | 98 | 40 | 45% | 2658 | 25% |
|  |  | E1 | 2901 | 74 | 64 | 56% | 2808 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2817 | 122 | 36 | 75% | 2385 | 17% |
|  |  | E1 | 2726 | 77 | 62 | 47% | 2757 | 13% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2349 | 82 | 56 | 58% | 2242 | 20% |
|  |  | E1 | 2399 | 69 | 86 | 45% | 2472 | 10% |