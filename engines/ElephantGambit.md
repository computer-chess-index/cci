# Engine: ElephantGambit

Author: Ek Alexander Loodin

Home: https://github.com/looak/elephant

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6.0 | 2026-11-19 | 2527<sub>(+113) | 2813<sub>(+43) | 2878<sub>(+47) |  |
| 1.3.2 | 2026-10-25 | 2414<sub>(+150) | 2770<sub>(+179) | 2831<sub>(+174) |  |
| 1.0.0 | 2026-10-14 | 2264<sub>(-12) | 2591<sub>(+72) | 2657<sub>(+6) |  |
| 0.15.2 | 2026-10-11 | 2276<sub>(+1458) | 2519<sub>(+new) | 2651<sub>(+25) |  |
| 0.15.1 | 2026-10-11 | 818 |  | 2626 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6.0 | 2026-11-19 | 2510<sub>(+26) | 2784<sub>(+35) | 2886<sub>(+70) |  |
| 1.3.2 | 2026-10-25 | 2484<sub>(+261) | 2749<sub>(+254) | 2816<sub>(+179) |  |
| 1.0.0 | 2026-10-14 | 2223<sub>(-32) | 2495<sub>(-98) | 2637<sub>(+84) |  |
| 0.15.2 | 2026-10-11 | 2255 | 2593 | 2553 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.15.2 | 2026-10-11 | 2255 | 2593 | 2553 |  |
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

Generated: 2026-12-02 05:38:18

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.15.2", "1.0.0", "1.3.2", "1.6.0"]
  y-axis "Elo Rating" 2200 --> 2900
  line "E1: STC (8.0+0.08s)" [2276, 2264, 2414, 2527]
  line "E1: LTC (60.0+0.60s)" [2519, 2591, 2770, 2813]
  line "E1: VLTC (2m24s+1.12s)" [2651, 2657, 2831, 2878]
  line "P1: STC (8.0+0.08s)" [2255, 2223, 2484, 2510]
  line "P1: LTC (60.0+0.60s)" [2593, 2495, 2749, 2784]
  line "P1: VLTC (2m24s+1.12s)" [2553, 2637, 2816, 2886]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2886 | 47 | 144 | 56% | 2830 | 38% |
|  |  | E1 | 2878 | 36 | 232 | 51% | 2870 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2784 | 47 | 146 | 50% | 2781 | 31% |
|  |  | E1 | 2813 | 31 | 328 | 52% | 2796 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2510 | 39 | 222 | 43% | 2568 | 30% |
|  |  | E1 | 2527 | 37 | 237 | 53% | 2504 | 35% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2831 | 30 | 368 | 52% | 2813 | 34% |
|  |  | P1 | 2816 | 35 | 260 | 47% | 2847 | 37% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2749 | 38 | 232 | 48% | 2769 | 33% |
|  |  | E1 | 2770 | 30 | 372 | 49% | 2778 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2484 | 40 | 212 | 50% | 2485 | 27% |
|  |  | E1 | 2414 | 34 | 292 | 50% | 2411 | 30% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2637 | 40 | 208 | 52% | 2627 | 28% |
|  |  | E1 | 2657 | 39 | 232 | 50% | 2664 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2495 | 42 | 186 | 50% | 2512 | 29% |
|  |  | E1 | 2591 | 37 | 254 | 49% | 2591 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2223 | 39 | 236 | 57% | 2168 | 22% |
|  |  | E1 | 2264 | 38 | 256 | 50% | 2256 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.15.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2553 | 64 | 82 | 53% | 2520 | 28% |
|  |  | E1 | 2651 | 50 | 132 | 49% | 2662 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2593 | 58 | 104 | 55% | 2534 | 28% |
|  |  | E1 | 2519 | 52 | 122 | 51% | 2500 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2255 | 65 | 90 | 55% | 2194 | 17% |
|  |  | E1 | 2276 | 49 | 156 | 55% | 2157 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.15.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2626 | 87 | 48 | 51% | 2604 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1732 | 332 | 16 | 100% | 693 | 0% |
|  |  | E1 | 818 | 341 | 6 | 100% | 252 | 0% |