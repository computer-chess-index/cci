# Engine: ElephantGambit

Author: Ek Alexander Loodin

Home: https://github.com/looak/elephant

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6.0 | 2026-11-19 | 2512<sub>(+98) | 2815<sub>(+43) | 2876<sub>(+45) |  |
| 1.3.2 | 2026-10-25 | 2414<sub>(+149) | 2772<sub>(+180) | 2831<sub>(+173) |  |
| 1.0.0 | 2026-10-14 | 2265<sub>(-12) | 2592<sub>(+72) | 2658<sub>(+5) |  |
| 0.15.2 | 2026-10-11 | 2277<sub>(+1459) | 2520<sub>(+new) | 2653<sub>(+27) |  |
| 0.15.1 | 2026-10-11 | 818 |  | 2626 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6.0 | 2026-11-19 | 2533<sub>(+46) | 2797<sub>(+43) | 2890<sub>(+68) |  |
| 1.3.2 | 2026-10-25 | 2487<sub>(+258) | 2754<sub>(+255) | 2822<sub>(+181) |  |
| 1.0.0 | 2026-10-14 | 2229<sub>(-30) | 2499<sub>(-100) | 2641<sub>(+83) |  |
| 0.15.2 | 2026-10-11 | 2259 | 2599 | 2558 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.15.2 | 2026-10-11 | 2259 | 2599 | 2558 |  |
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

Generated: 2026-11-30 05:38:10

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.15.2", "1.0.0", "1.3.2", "1.6.0"]
  y-axis "Elo Rating" 2200 --> 2900
  line "E1: STC (8.0+0.08s)" [2277, 2265, 2414, 2512]
  line "E1: LTC (60.0+0.60s)" [2520, 2592, 2772, 2815]
  line "E1: VLTC (2m24s+1.12s)" [2653, 2658, 2831, 2876]
  line "P1: STC (8.0+0.08s)" [2259, 2229, 2487, 2533]
  line "P1: LTC (60.0+0.60s)" [2599, 2499, 2754, 2797]
  line "P1: VLTC (2m24s+1.12s)" [2558, 2641, 2822, 2890]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2890 | 48 | 136 | 57% | 2831 | 40% |
|  |  | E1 | 2876 | 37 | 224 | 50% | 2871 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2797 | 51 | 126 | 51% | 2785 | 28% |
|  |  | E1 | 2815 | 31 | 328 | 52% | 2797 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2533 | 42 | 188 | 44% | 2581 | 30% |
|  |  | E1 | 2512 | 40 | 197 | 51% | 2503 | 37% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2831 | 30 | 364 | 52% | 2815 | 34% |
|  |  | P1 | 2822 | 35 | 260 | 47% | 2853 | 37% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2772 | 30 | 368 | 49% | 2780 | 33% |
|  |  | P1 | 2754 | 38 | 232 | 48% | 2773 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2414 | 34 | 292 | 50% | 2411 | 30% |
|  |  | P1 | 2487 | 40 | 212 | 50% | 2488 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2641 | 40 | 208 | 52% | 2631 | 28% |
|  |  | E1 | 2658 | 39 | 232 | 50% | 2665 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2499 | 42 | 186 | 50% | 2516 | 29% |
|  |  | E1 | 2592 | 37 | 254 | 49% | 2592 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2229 | 39 | 236 | 57% | 2174 | 22% |
|  |  | E1 | 2265 | 38 | 256 | 50% | 2257 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.15.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2653 | 50 | 132 | 49% | 2664 | 28% |
|  |  | P1 | 2558 | 64 | 82 | 53% | 2526 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2520 | 52 | 122 | 51% | 2502 | 30% |
|  |  | P1 | 2599 | 58 | 104 | 55% | 2538 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2259 | 65 | 90 | 55% | 2198 | 17% |
|  |  | E1 | 2277 | 49 | 156 | 55% | 2159 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.15.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2626 | 87 | 48 | 51% | 2604 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1735 | 332 | 16 | 100% | 695 | 0% |
|  |  | E1 | 818 | 341 | 6 | 100% | 252 | 0% |