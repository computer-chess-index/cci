# Engine: Maharajah

Author: Oleksandr Velykotskyi

Home: https://github.com/Villi14/MaharajahCXX

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-11-21 | 2558<sub>(-48) | 2888<sub>(+11) | 2985<sub>(-16) |  |
| 1.4.1 | 2026-11-17 | 2606<sub>(+49) | 2877<sub>(+11) | 3001<sub>(+49) |  |
| 1.4.0 | 2026-11-15 | 2557<sub>(+159) | 2866<sub>(+142) | 2952<sub>(+51) |  |
| 1.3.2 | 2026-11-11 | 2398 | 2724 | 2901 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.5.0 | 2026-11-21 | 2626<sub>(-2) | 2903<sub>(+27) | 2962<sub>(+3) |  |
| 1.4.1 | 2026-11-17 | 2628<sub>(+47) | 2876<sub>(-2) | 2959<sub>(+1) |  |
| 1.4.0 | 2026-11-15 | 2581<sub>(+233) | 2878<sub>(+66) | 2958<sub>(+219) |  |
| 1.3.2 | 2026-11-11 | 2348 | 2812 | 2739 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.3.2 | 2026-11-11 | 2348 | 2812 | 2739 |  |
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

Generated: 2026-12-02 05:40:41

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.3.2", "1.4.0", "1.4.1", "1.5.0"]
  y-axis "Elo Rating" 2300 --> 3100
  line "E1: STC (8.0+0.08s)" [2398, 2557, 2606, 2558]
  line "E1: LTC (60.0+0.60s)" [2724, 2866, 2877, 2888]
  line "E1: VLTC (2m24s+1.12s)" [2901, 2952, 3001, 2985]
  line "P1: STC (8.0+0.08s)" [2348, 2581, 2628, 2626]
  line "P1: LTC (60.0+0.60s)" [2812, 2878, 2876, 2903]
  line "P1: VLTC (2m24s+1.12s)" [2739, 2958, 2959, 2962]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2962 | 41 | 190 | 57% | 2900 | 38% |
|  |  | E1 | 2985 | 33 | 286 | 54% | 2948 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2903 | 50 | 128 | 51% | 2893 | 33% |
|  |  | E1 | 2888 | 34 | 304 | 52% | 2870 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2626 | 52 | 128 | 50% | 2623 | 24% |
|  |  | E1 | 2558 | 38 | 230 | 52% | 2542 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2959 | 40 | 198 | 52% | 2943 | 31% |
|  |  | E1 | 3001 | 37 | 232 | 49% | 3011 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2876 | 47 | 146 | 49% | 2885 | 28% |
|  |  | E1 | 2877 | 37 | 244 | 51% | 2870 | 31% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2628 | 40 | 204 | 50% | 2628 | 29% |
|  |  | E1 | 2606 | 39 | 228 | 52% | 2587 | 22% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2958 | 41 | 178 | 44% | 3013 | 41% |
|  |  | E1 | 2952 | 47 | 148 | 48% | 2978 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2878 | 45 | 160 | 54% | 2842 | 34% |
|  |  | E1 | 2866 | 41 | 198 | 48% | 2884 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2581 | 47 | 152 | 54% | 2538 | 25% |
|  |  | E1 | 2557 | 43 | 184 | 48% | 2574 | 28% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2739 | 98 | 40 | 45% | 2654 | 25% |
|  |  | E1 | 2901 | 74 | 64 | 56% | 2807 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2812 | 122 | 36 | 75% | 2383 | 17% |
|  |  | E1 | 2724 | 77 | 62 | 47% | 2755 | 13% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2348 | 82 | 56 | 58% | 2241 | 20% |
|  |  | E1 | 2398 | 69 | 86 | 45% | 2471 | 10% |