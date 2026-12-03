# Engine: ElephantGambit

Author: Ek Alexander Loodin

Home: https://github.com/looak/elephant

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6.0 | 2026-11-19 | 2523<sub>(+111) | 2811<sub>(+43) | 2876<sub>(+45) |  |
| 1.3.2 | 2026-10-25 | 2412<sub>(+148) | 2768<sub>(+180) | 2831<sub>(+178) |  |
| 1.0.0 | 2026-10-14 | 2264<sub>(-12) | 2588<sub>(+72) | 2653<sub>(+4) |  |
| 0.15.2 | 2026-10-11 | 2276<sub>(+1458) | 2516<sub>(+new) | 2649<sub>(+26) |  |
| 0.15.1 | 2026-10-11 | 818 |  | 2623 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6.0 | 2026-11-19 | 2515<sub>(+27) | 2786<sub>(+35) | 2889<sub>(+70) |  |
| 1.3.2 | 2026-10-25 | 2488<sub>(+262) | 2751<sub>(+252) | 2819<sub>(+180) |  |
| 1.0.0 | 2026-10-14 | 2226<sub>(-31) | 2499<sub>(-97) | 2639<sub>(+83) |  |
| 0.15.2 | 2026-10-11 | 2257 | 2596 | 2556 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.15.2 | 2026-10-11 | 2257 | 2596 | 2556 |  |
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

Generated: 2026-12-03 05:38:42

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.15.2", "1.0.0", "1.3.2", "1.6.0"]
  y-axis "Elo Rating" 2200 --> 2900
  line "E1: STC (8.0+0.08s)" [2276, 2264, 2412, 2523]
  line "E1: LTC (60.0+0.60s)" [2516, 2588, 2768, 2811]
  line "E1: VLTC (2m24s+1.12s)" [2649, 2653, 2831, 2876]
  line "P1: STC (8.0+0.08s)" [2257, 2226, 2488, 2515]
  line "P1: LTC (60.0+0.60s)" [2596, 2499, 2751, 2786]
  line "P1: VLTC (2m24s+1.12s)" [2556, 2639, 2819, 2889]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2889 | 47 | 144 | 56% | 2832 | 38% |
|  |  | E1 | 2876 | 36 | 232 | 51% | 2867 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2786 | 47 | 146 | 50% | 2784 | 31% |
|  |  | E1 | 2811 | 31 | 328 | 52% | 2792 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2515 | 36 | 260 | 45% | 2561 | 30% |
|  |  | E1 | 2523 | 36 | 241 | 52% | 2503 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2831 | 30 | 372 | 53% | 2811 | 34% |
|  |  | P1 | 2819 | 35 | 260 | 47% | 2850 | 37% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2768 | 30 | 372 | 49% | 2776 | 33% |
|  |  | P1 | 2751 | 38 | 232 | 48% | 2770 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2412 | 34 | 292 | 50% | 2410 | 30% |
|  |  | P1 | 2488 | 40 | 212 | 50% | 2489 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2639 | 40 | 208 | 52% | 2630 | 28% |
|  |  | E1 | 2653 | 39 | 232 | 50% | 2661 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2499 | 42 | 186 | 50% | 2516 | 29% |
|  |  | E1 | 2588 | 37 | 254 | 49% | 2588 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2226 | 39 | 236 | 57% | 2169 | 22% |
|  |  | E1 | 2264 | 38 | 256 | 50% | 2256 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.15.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2649 | 50 | 132 | 49% | 2660 | 28% |
|  |  | P1 | 2556 | 64 | 82 | 53% | 2523 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2516 | 52 | 122 | 51% | 2498 | 30% |
|  |  | P1 | 2596 | 58 | 104 | 55% | 2537 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2257 | 65 | 90 | 55% | 2195 | 17% |
|  |  | E1 | 2276 | 49 | 156 | 55% | 2157 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.15.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2623 | 87 | 48 | 51% | 2601 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1731 | 332 | 16 | 100% | 694 | 0% |
|  |  | E1 | 818 | 341 | 6 | 100% | 252 | 0% |