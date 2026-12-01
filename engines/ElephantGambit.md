# Engine: ElephantGambit

Author: Ek Alexander Loodin

Home: https://github.com/looak/elephant

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6.0 | 2026-11-19 | 2522<sub>(+107) | 2815<sub>(+43) | 2880<sub>(+48) |  |
| 1.3.2 | 2026-10-25 | 2415<sub>(+150) | 2772<sub>(+180) | 2832<sub>(+175) |  |
| 1.0.0 | 2026-10-14 | 2265<sub>(-12) | 2592<sub>(+72) | 2657<sub>(+4) |  |
| 0.15.2 | 2026-10-11 | 2277<sub>(+1459) | 2520<sub>(+new) | 2653<sub>(+27) |  |
| 0.15.1 | 2026-10-11 | 818 |  | 2626 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.6.0 | 2026-11-19 | 2533<sub>(+46) | 2792<sub>(+41) | 2890<sub>(+70) |  |
| 1.3.2 | 2026-10-25 | 2487<sub>(+261) | 2751<sub>(+253) | 2820<sub>(+181) |  |
| 1.0.0 | 2026-10-14 | 2226<sub>(-31) | 2498<sub>(-99) | 2639<sub>(+82) |  |
| 0.15.2 | 2026-10-11 | 2257 | 2597 | 2557 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.15.2 | 2026-10-11 | 2257 | 2597 | 2557 |  |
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

Generated: 2026-12-01 05:38:15

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.15.2", "1.0.0", "1.3.2", "1.6.0"]
  y-axis "Elo Rating" 2200 --> 2900
  line "E1: STC (8.0+0.08s)" [2277, 2265, 2415, 2522]
  line "E1: LTC (60.0+0.60s)" [2520, 2592, 2772, 2815]
  line "E1: VLTC (2m24s+1.12s)" [2653, 2657, 2832, 2880]
  line "P1: STC (8.0+0.08s)" [2257, 2226, 2487, 2533]
  line "P1: LTC (60.0+0.60s)" [2597, 2498, 2751, 2792]
  line "P1: VLTC (2m24s+1.12s)" [2557, 2639, 2820, 2890]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2890 | 47 | 144 | 56% | 2834 | 38% |
|  |  | E1 | 2880 | 36 | 232 | 51% | 2871 | 41% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2792 | 50 | 130 | 51% | 2785 | 29% |
|  |  | E1 | 2815 | 31 | 328 | 52% | 2796 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2533 | 41 | 190 | 45% | 2579 | 31% |
|  |  | E1 | 2522 | 38 | 217 | 52% | 2504 | 36% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.3.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2832 | 30 | 368 | 52% | 2815 | 34% |
|  |  | P1 | 2820 | 35 | 260 | 47% | 2850 | 37% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2772 | 30 | 372 | 49% | 2780 | 33% |
|  |  | P1 | 2751 | 38 | 232 | 48% | 2772 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2487 | 40 | 212 | 50% | 2488 | 27% |
|  |  | E1 | 2415 | 34 | 292 | 50% | 2412 | 30% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2639 | 40 | 208 | 52% | 2630 | 28% |
|  |  | E1 | 2657 | 39 | 232 | 50% | 2665 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2498 | 42 | 186 | 50% | 2515 | 29% |
|  |  | E1 | 2592 | 37 | 254 | 49% | 2592 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2226 | 39 | 236 | 57% | 2171 | 22% |
|  |  | E1 | 2265 | 38 | 256 | 50% | 2257 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.15.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2653 | 50 | 132 | 49% | 2664 | 28% |
|  |  | P1 | 2557 | 64 | 82 | 53% | 2525 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2597 | 58 | 104 | 55% | 2537 | 28% |
|  |  | E1 | 2520 | 52 | 122 | 51% | 2502 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2257 | 65 | 90 | 55% | 2195 | 17% |
|  |  | E1 | 2277 | 49 | 156 | 55% | 2159 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.15.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2626 | 87 | 48 | 51% | 2604 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1737 | 332 | 16 | 100% | 697 | 0% |
|  |  | E1 | 818 | 341 | 6 | 100% | 252 | 0% |