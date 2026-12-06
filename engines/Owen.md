# Engine: Owen

Author: Hemesh Kasukurthy

Home: https://github.com/HSR-projects/Owen

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.1.0 | 2026-09-19 | 350<sub>(-1705) | 379<sub>(-2306) | 444<sub>(-2352) |  |
| 1.0.0 | 2026-06-20 | 2055 | 2685 | 2796 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.1.0 | 2026-09-19 | 289<sub>(-1874) | 313<sub>(-2411) | 343<sub>(-2491) |  |
| 1.0.0 | 2026-06-20 | 2163 | 2724 | 2834 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.0 | 2026-06-20 | 2261 | 2776 | 2898 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Owen+<version>&body=###%20Engine%20name%0AOwen%0A%0A###%20Version%0A1.0.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 09:33:17

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "2.1.0"]
  y-axis "Elo Rating" 200 --> 2900
  line "E1: STC (8.0+0.08s)" [2055, 350]
  line "E1: LTC (60.0+0.60s)" [2685, 379]
  line "E1: VLTC (2m24s+1.12s)" [2796, 444]
  line "P1: STC (8.0+0.08s)" [2163, 289]
  line "P1: LTC (60.0+0.60s)" [2724, 313]
  line "P1: VLTC (2m24s+1.12s)" [2834, 343]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 444 | 47 | 266 | 23% | 1108 | 17% |
|  |  | P1 | 343 | 66 | 160 | 18% | 1412 | 15% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 313 | 62 | 144 | 23% | 1162 | 23% |
|  |  | E1 | 379 | 47 | 208 | 34% | 871 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 289 | 67 | 108 | 28% | 891 | 23% |
|  |  | E1 | 350 | 38 | 256 | 46% | 486 | 36% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2898 | 26 | 434 | 47% | 2923 | 48% |
|  |  | P1 | 2834 | 33 | 262 | 48% | 2849 | 50% |
|  |  | E1 | 2796 | 27 | 396 | 47% | 2824 | 49% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2776 | 30 | 336 | 47% | 2796 | 46% |
|  |  | P1 | 2724 | 35 | 242 | 49% | 2735 | 50% |
|  |  | E1 | 2685 | 29 | 362 | 46% | 2707 | 46% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2261 | 25 | 456 | 47% | 2288 | 48% |
|  |  | P1 | 2163 | 37 | 224 | 46% | 2210 | 46% |
|  |  | E1 | 2055 | 30 | 344 | 43% | 2126 | 43% |