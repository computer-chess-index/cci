# Engine: Maharajah

Author: Oleksandr Velykotskyi

Home: https://github.com/Villi14/MaharajahCXX

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-11-21 | 2565<sub>(-47) | 2878<sub>(+1) | 2986<sub>(-34) |  |
| 1.4.1 | 2026-11-17 | 2612<sub>(+54) | 2877<sub>(+11) | 3020<sub>(+69) |  |
| 1.4.0 | 2026-11-15 | 2558<sub>(+160) | 2866<sub>(+142) | 2951<sub>(+50) |  |
| 1.3.2 | 2026-11-11 | 2398 | 2724 | 2901 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-11-21 | 2635<sub>(+8) | 2907<sub>(+17) | 2962<sub>(0) |  |
| 1.4.1 | 2026-11-17 | 2627<sub>(+43) | 2890<sub>(+12) | 2962<sub>(+3) |  |
| 1.4.0 | 2026-11-15 | 2584<sub>(+234) | 2878<sub>(+61) | 2959<sub>(+217) |  |
| 1.3.2 | 2026-11-11 | 2350 | 2817 | 2742 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-11 | 2350 | 2817 | 2742 |  |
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

Generated: 2026-11-29 05:40:20

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.3.2", "1.4.0", "1.4.1", "1.5.0"]
  y-axis "Elo Rating" 2300 --> 3100
  line "E1: STC (8.0+0.08s)" [2398, 2558, 2612, 2565]
  line "E1: LTC (60.0+0.60s)" [2724, 2866, 2877, 2878]
  line "E1: VLTC (2m24s+1.12s)" [2901, 2951, 3020, 2986]
  line "P1: STC (8.0+0.08s)" [2350, 2584, 2627, 2635]
  line "P1: LTC (60.0+0.60s)" [2817, 2878, 2890, 2907]
  line "P1: VLTC (2m24s+1.12s)" [2742, 2959, 2962, 2962]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2962 | 43 | 170 | 57% | 2896 | 38% |
|  |  | E1 | 2986 | 35 | 262 | 55% | 2944 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2907 | 55 | 104 | 51% | 2896 | 35% |
|  |  | E1 | 2878 | 37 | 248 | 51% | 2865 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2565 | 42 | 188 | 52% | 2542 | 27% |
|  |  | P1 | 2635 | 58 | 100 | 52% | 2622 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2962 | 40 | 198 | 52% | 2946 | 31% |
|  |  | E1 | 3020 | 39 | 204 | 51% | 3012 | 35% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2890 | 49 | 138 | 50% | 2888 | 28% |
|  |  | E1 | 2877 | 37 | 244 | 51% | 2870 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2627 | 41 | 192 | 49% | 2633 | 30% |
|  |  | E1 | 2612 | 40 | 224 | 53% | 2587 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2959 | 41 | 178 | 44% | 3015 | 41% |
|  |  | E1 | 2951 | 47 | 148 | 48% | 2977 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2878 | 45 | 160 | 54% | 2843 | 34% |
|  |  | E1 | 2866 | 41 | 198 | 48% | 2884 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2558 | 43 | 184 | 48% | 2574 | 28% |
|  |  | P1 | 2584 | 47 | 152 | 54% | 2541 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2742 | 98 | 40 | 45% | 2657 | 25% |
|  |  | E1 | 2901 | 74 | 64 | 56% | 2808 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2817 | 122 | 36 | 75% | 2387 | 17% |
|  |  | E1 | 2724 | 77 | 62 | 47% | 2755 | 13% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2350 | 82 | 56 | 58% | 2242 | 20% |
|  |  | E1 | 2398 | 69 | 86 | 45% | 2471 | 10% |