# Engine: ElephantGambit

Author: Ek Alexander Loodin

Home: https://github.com/looak/elephant

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6.0 | 2026-11-19 | 2481<sub>(+113) | 2762<sub>(+39) | 2838<sub>(+52) |  |
| 1.3.2 | 2026-10-25 | 2368<sub>(+150) | 2723<sub>(+181) | 2786<sub>(+179) |  |
| 1.0.0 | 2026-10-14 | 2218<sub>(-12) | 2542<sub>(+70) | 2607<sub>(+3) |  |
| 0.15.2 | 2026-10-11 | 2230<sub>(+1406) | 2472<sub>(+new) | 2604<sub>(+27) |  |
| 0.15.1 | 2026-10-11 | 824 |  | 2577 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6.0 | 2026-11-19 | 2520<sub>(+28) | 2790<sub>(+40) | 2892<sub>(+69) |  |
| 1.3.2 | 2026-10-25 | 2492<sub>(+262) | 2750<sub>(+247) | 2823<sub>(+180) |  |
| 1.0.0 | 2026-10-14 | 2230<sub>(-31) | 2503<sub>(-97) | 2643<sub>(+83) |  |
| 0.15.2 | 2026-10-11 | 2261 | 2600 | 2560 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.15.2 | 2026-10-11 | 2261 | 2600 | 2560 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+ElephantGambit+<version>&body=###%20Engine%20name%0AElephantGambit%0A%0A###%20Version%0A1.6.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-05 08:15:13

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.15.2", "1.0.0", "1.3.2", "1.6.0"]
  y-axis "Elo Rating" 2200 --> 2900
  line "E1: STC (8.0+0.08s)" [2230, 2218, 2368, 2481]
  line "E1: LTC (60.0+0.60s)" [2472, 2542, 2723, 2762]
  line "E1: VLTC (2m24s+1.12s)" [2604, 2607, 2786, 2838]
  line "P1: STC (8.0+0.08s)" [2261, 2230, 2492, 2520]
  line "P1: LTC (60.0+0.60s)" [2600, 2503, 2750, 2790]
  line "P1: VLTC (2m24s+1.12s)" [2560, 2643, 2823, 2892]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2892 | 46 | 148 | 56% | 2836 | 38% |
|  |  | E1 | 2838 | 35 | 252 | 51% | 2826 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2790 | 47 | 146 | 50% | 2788 | 31% |
|  |  | E1 | 2762 | 30 | 344 | 52% | 2750 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2520 | 35 | 262 | 45% | 2564 | 31% |
|  |  | E1 | 2481 | 36 | 249 | 52% | 2460 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2823 | 35 | 260 | 47% | 2853 | 37% |
|  |  | E1 | 2786 | 30 | 372 | 53% | 2766 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2723 | 30 | 372 | 49% | 2731 | 33% |
|  |  | P1 | 2750 | 37 | 236 | 47% | 2774 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2368 | 34 | 292 | 50% | 2364 | 30% |
|  |  | P1 | 2492 | 40 | 212 | 50% | 2493 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2643 | 40 | 208 | 52% | 2634 | 28% |
|  |  | E1 | 2607 | 39 | 232 | 50% | 2615 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2503 | 42 | 186 | 50% | 2520 | 29% |
|  |  | E1 | 2542 | 37 | 254 | 49% | 2542 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2230 | 39 | 236 | 57% | 2174 | 22% |
|  |  | E1 | 2218 | 38 | 256 | 50% | 2211 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.15.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2604 | 50 | 132 | 49% | 2615 | 28% |
|  |  | P1 | 2560 | 64 | 82 | 53% | 2527 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2472 | 52 | 122 | 51% | 2453 | 30% |
|  |  | P1 | 2600 | 58 | 104 | 55% | 2541 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2230 | 49 | 156 | 55% | 2113 | 24% |
|  |  | P1 | 2261 | 65 | 90 | 55% | 2199 | 17% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.15.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2577 | 87 | 48 | 51% | 2556 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1732 | 332 | 16 | 100% | 695 | 0% |
|  |  | E1 | 824 | 342 | 6 | 100% | 255 | 0% |