# Engine: ElephantGambit

Author: Ek Alexander Loodin

Home: https://github.com/looak/elephant

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6.0 | 2026-11-19 | 2480<sub>(+112) | 2763<sub>(+39) | 2836<sub>(+48) |  |
| 1.3.2 | 2026-10-25 | 2368<sub>(+150) | 2724<sub>(+182) | 2788<sub>(+181) |  |
| 1.0.0 | 2026-10-14 | 2218<sub>(-12) | 2542<sub>(+70) | 2607<sub>(+3) |  |
| 0.15.2 | 2026-10-11 | 2230<sub>(+1425) | 2472<sub>(+new) | 2604<sub>(+25) |  |
| 0.15.1 | 2026-10-11 | 805 |  | 2579 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6.0 | 2026-11-19 | 2523<sub>(+28) | 2797<sub>(+44) | 2911<sub>(+85) |  |
| 1.3.2 | 2026-10-25 | 2495<sub>(+265) | 2753<sub>(+247) | 2826<sub>(+180) |  |
| 1.0.0 | 2026-10-14 | 2230<sub>(-31) | 2506<sub>(-97) | 2646<sub>(+84) |  |
| 0.15.2 | 2026-10-11 | 2261 | 2603 | 2562 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.15.2 | 2026-10-11 | 2261 | 2603 | 2562 |  |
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

Generated: 2026-12-07 06:14:09

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.15.2", "1.0.0", "1.3.2", "1.6.0"]
  y-axis "Elo Rating" 2200 --> 3000
  line "E1: STC (8.0+0.08s)" [2230, 2218, 2368, 2480]
  line "E1: LTC (60.0+0.60s)" [2472, 2542, 2724, 2763]
  line "E1: VLTC (2m24s+1.12s)" [2604, 2607, 2788, 2836]
  line "P1: STC (8.0+0.08s)" [2261, 2230, 2495, 2523]
  line "P1: LTC (60.0+0.60s)" [2603, 2506, 2753, 2797]
  line "P1: VLTC (2m24s+1.12s)" [2562, 2646, 2826, 2911]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2911 | 39 | 208 | 55% | 2861 | 39% |
|  |  | E1 | 2836 | 35 | 256 | 51% | 2827 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2797 | 46 | 150 | 51% | 2792 | 32% |
|  |  | E1 | 2763 | 30 | 344 | 52% | 2750 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2523 | 35 | 262 | 45% | 2566 | 31% |
|  |  | E1 | 2480 | 36 | 253 | 52% | 2461 | 34% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2788 | 30 | 372 | 53% | 2766 | 34% |
|  |  | P1 | 2826 | 35 | 260 | 47% | 2857 | 37% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2753 | 36 | 248 | 47% | 2777 | 33% |
|  |  | E1 | 2724 | 30 | 372 | 49% | 2732 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2495 | 40 | 212 | 50% | 2496 | 27% |
|  |  | E1 | 2368 | 34 | 292 | 50% | 2365 | 30% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2646 | 40 | 208 | 52% | 2637 | 28% |
|  |  | E1 | 2607 | 39 | 232 | 50% | 2615 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2506 | 42 | 186 | 50% | 2523 | 29% |
|  |  | E1 | 2542 | 37 | 254 | 49% | 2542 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2230 | 39 | 236 | 57% | 2174 | 22% |
|  |  | E1 | 2218 | 38 | 256 | 50% | 2210 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.15.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2562 | 64 | 82 | 53% | 2530 | 28% |
|  |  | E1 | 2604 | 50 | 132 | 49% | 2615 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2603 | 58 | 104 | 55% | 2542 | 28% |
|  |  | E1 | 2472 | 52 | 122 | 51% | 2453 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2261 | 65 | 90 | 55% | 2199 | 17% |
|  |  | E1 | 2230 | 49 | 156 | 55% | 2113 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.15.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2579 | 87 | 48 | 51% | 2557 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1725 | 331 | 16 | 100% | 693 | 0% |
|  |  | E1 | 805 | 342 | 6 | 100% | 240 | 0% |