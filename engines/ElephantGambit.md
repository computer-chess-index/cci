# Engine: ElephantGambit

Author: Ek Alexander Loodin

Home: https://github.com/looak/elephant

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6.0 | 2026-11-19 | 2527<sub>(+115) | 2811<sub>(+43) | 2885<sub>(+53) |  |
| 1.3.2 | 2026-10-25 | 2412<sub>(+148) | 2768<sub>(+179) | 2832<sub>(+179) |  |
| 1.0.0 | 2026-10-14 | 2264<sub>(-12) | 2589<sub>(+73) | 2653<sub>(+4) |  |
| 0.15.2 | 2026-10-11 | 2276<sub>(+1457) | 2516<sub>(+new) | 2649<sub>(+26) |  |
| 0.15.1 | 2026-10-11 | 819 |  | 2623 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6.0 | 2026-11-19 | 2518<sub>(+29) | 2788<sub>(+41) | 2886<sub>(+66) |  |
| 1.3.2 | 2026-10-25 | 2489<sub>(+261) | 2747<sub>(+247) | 2820<sub>(+179) |  |
| 1.0.0 | 2026-10-14 | 2228<sub>(-31) | 2500<sub>(-97) | 2641<sub>(+84) |  |
| 0.15.2 | 2026-10-11 | 2259 | 2597 | 2557 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.15.2 | 2026-10-11 | 2259 | 2597 | 2557 |  |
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

Generated: 2026-12-04 05:38:18

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.15.2", "1.0.0", "1.3.2", "1.6.0"]
  y-axis "Elo Rating" 2200 --> 2900
  line "E1: STC (8.0+0.08s)" [2276, 2264, 2412, 2527]
  line "E1: LTC (60.0+0.60s)" [2516, 2589, 2768, 2811]
  line "E1: VLTC (2m24s+1.12s)" [2649, 2653, 2832, 2885]
  line "P1: STC (8.0+0.08s)" [2259, 2228, 2489, 2518]
  line "P1: LTC (60.0+0.60s)" [2597, 2500, 2747, 2788]
  line "P1: VLTC (2m24s+1.12s)" [2557, 2641, 2820, 2886]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2886 | 46 | 146 | 56% | 2834 | 38% |
|  |  | E1 | 2885 | 35 | 244 | 52% | 2870 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2788 | 47 | 146 | 50% | 2785 | 31% |
|  |  | E1 | 2811 | 31 | 332 | 52% | 2793 | 37% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2518 | 35 | 262 | 45% | 2561 | 31% |
|  |  | E1 | 2527 | 36 | 245 | 53% | 2504 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2820 | 35 | 260 | 47% | 2850 | 37% |
|  |  | E1 | 2832 | 30 | 372 | 53% | 2811 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2768 | 30 | 372 | 49% | 2777 | 33% |
|  |  | P1 | 2747 | 37 | 236 | 47% | 2772 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2412 | 34 | 292 | 50% | 2410 | 30% |
|  |  | P1 | 2489 | 40 | 212 | 50% | 2491 | 27% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2641 | 40 | 208 | 52% | 2631 | 28% |
|  |  | E1 | 2653 | 39 | 232 | 50% | 2661 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2500 | 42 | 186 | 50% | 2518 | 29% |
|  |  | E1 | 2589 | 37 | 254 | 49% | 2588 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2228 | 39 | 236 | 57% | 2171 | 22% |
|  |  | E1 | 2264 | 38 | 256 | 50% | 2256 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.15.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2649 | 50 | 132 | 49% | 2661 | 28% |
|  |  | P1 | 2557 | 64 | 82 | 53% | 2525 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2516 | 52 | 122 | 51% | 2498 | 30% |
|  |  | P1 | 2597 | 58 | 104 | 55% | 2538 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2276 | 49 | 156 | 55% | 2157 | 24% |
|  |  | P1 | 2259 | 65 | 90 | 55% | 2196 | 17% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.15.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2623 | 87 | 48 | 51% | 2601 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1729 | 332 | 16 | 100% | 694 | 0% |
|  |  | E1 | 819 | 341 | 6 | 100% | 252 | 0% |