# Engine: ElephantGambit

Author: Ek Alexander Loodin

Home: https://github.com/looak/elephant

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6.0 | 2026-11-19 | 2480<sub>(+113) | 2761<sub>(+39) | 2836<sub>(+51) |  |
| 1.3.2 | 2026-10-25 | 2367<sub>(+150) | 2722<sub>(+181) | 2785<sub>(+179) |  |
| 1.0.0 | 2026-10-14 | 2217<sub>(-12) | 2541<sub>(+70) | 2606<sub>(+5) |  |
| 0.15.2 | 2026-10-11 | 2229<sub>(+1415) | 2471<sub>(+new) | 2601<sub>(+25) |  |
| 0.15.1 | 2026-10-11 | 814 |  | 2576 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6.0 | 2026-11-19 | 2515<sub>(+28) | 2788<sub>(+45) | 2888<sub>(+71) |  |
| 1.3.2 | 2026-10-25 | 2487<sub>(+264) | 2743<sub>(+245) | 2817<sub>(+179) |  |
| 1.0.0 | 2026-10-14 | 2223<sub>(-32) | 2498<sub>(-97) | 2638<sub>(+84) |  |
| 0.15.2 | 2026-10-11 | 2255 | 2595 | 2554 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.15.2 | 2026-10-11 | 2255 | 2595 | 2554 |  |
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

Generated: 2026-12-06 08:46:30

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.15.2", "1.0.0", "1.3.2", "1.6.0"]
  y-axis "Elo Rating" 2200 --> 2900
  line "E1: STC (8.0+0.08s)" [2229, 2217, 2367, 2480]
  line "E1: LTC (60.0+0.60s)" [2471, 2541, 2722, 2761]
  line "E1: VLTC (2m24s+1.12s)" [2601, 2606, 2785, 2836]
  line "P1: STC (8.0+0.08s)" [2255, 2223, 2487, 2515]
  line "P1: LTC (60.0+0.60s)" [2595, 2498, 2743, 2788]
  line "P1: VLTC (2m24s+1.12s)" [2554, 2638, 2817, 2888]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2888 | 45 | 152 | 56% | 2832 | 38% |
|  |  | E1 | 2836 | 35 | 252 | 51% | 2824 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2788 | 46 | 150 | 51% | 2782 | 32% |
|  |  | E1 | 2761 | 30 | 344 | 52% | 2749 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2515 | 35 | 262 | 45% | 2558 | 31% |
|  |  | E1 | 2480 | 36 | 249 | 52% | 2458 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2817 | 35 | 260 | 47% | 2847 | 37% |
|  |  | E1 | 2785 | 30 | 372 | 53% | 2765 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2743 | 37 | 240 | 47% | 2769 | 33% |
|  |  | E1 | 2722 | 30 | 372 | 49% | 2730 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2487 | 40 | 212 | 50% | 2488 | 27% |
|  |  | E1 | 2367 | 34 | 292 | 50% | 2363 | 30% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2638 | 40 | 208 | 52% | 2627 | 28% |
|  |  | E1 | 2606 | 39 | 232 | 50% | 2612 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2498 | 42 | 186 | 50% | 2515 | 29% |
|  |  | E1 | 2541 | 37 | 254 | 49% | 2541 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2223 | 39 | 236 | 57% | 2167 | 22% |
|  |  | E1 | 2217 | 38 | 256 | 50% | 2209 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.15.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2554 | 64 | 82 | 53% | 2522 | 28% |
|  |  | E1 | 2601 | 50 | 132 | 49% | 2612 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2595 | 58 | 104 | 55% | 2534 | 28% |
|  |  | E1 | 2471 | 52 | 122 | 51% | 2452 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2255 | 65 | 90 | 55% | 2192 | 17% |
|  |  | E1 | 2229 | 49 | 156 | 55% | 2111 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.15.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2576 | 87 | 48 | 51% | 2554 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1721 | 331 | 16 | 100% | 690 | 0% |
|  |  | E1 | 814 | 341 | 6 | 100% | 248 | 0% |