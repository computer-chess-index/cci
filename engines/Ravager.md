# Engine: Ravager

Author: Abhinav Tiwari

Home: https://github.com/erensh27/Ravager

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3 | 2026-10-22 | 3355<sub>(+416) | 3599<sub>(+300) | 3640<sub>(+206) |  |
| 3.3.0 | 2026-10-09 | 2939<sub>(+405) | 3299<sub>(+320) | 3434<sub>(+320) |  |
| 2.0 | 2026-08-23 | 2534 | 2979 | 3114 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3 | 2026-10-22 | 3387<sub>(+359) | 3590<sub>(+269) | 3602<sub>(+191) |  |
| 3.3.0 | 2026-10-09 | 3028<sub>(+362) | 3321<sub>(+256) | 3411<sub>(+202) |  |
| 2.0 | 2026-08-23 | 2666 | 3065 | 3209 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-08-23 | 2757 | 3109 | 3220 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Ravager+<version>&body=###%20Engine%20name%0ARavager%0A%0A###%20Version%0A2.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-01 05:42:24

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["2.0", "3.3.0", "3"]
  y-axis "Elo Rating" 2500 --> 3700
  line "E1: STC (8.0+0.08s)" [2534, 2939, 3355]
  line "E1: LTC (60.0+0.60s)" [2979, 3299, 3599]
  line "E1: VLTC (2m24s+1.12s)" [3114, 3434, 3640]
  line "P1: STC (8.0+0.08s)" [2666, 3028, 3387]
  line "P1: LTC (60.0+0.60s)" [3065, 3321, 3590]
  line "P1: VLTC (2m24s+1.12s)" [3209, 3411, 3602]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3602 | 39 | 160 | 55% | 3568 | 81% |
|  |  | E1 | 3640 | 28 | 294 | 48% | 3652 | 86% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3590 | 35 | 196 | 46% | 3611 | 82% |
|  |  | E1 | 3599 | 31 | 250 | 53% | 3575 | 80% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3387 | 37 | 184 | 53% | 3363 | 71% |
|  |  | E1 | 3355 | 24 | 446 | 54% | 3324 | 62% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3411 | 41 | 150 | 53% | 3391 | 71% |
|  |  | E1 | 3434 | 31 | 260 | 50% | 3433 | 77% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3321 | 27 | 354 | 56% | 3275 | 68% |
|  |  | E1 | 3299 | 27 | 352 | 54% | 3268 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3028 | 33 | 258 | 49% | 3013 | 53% |
|  |  | E1 | 2939 | 31 | 302 | 52% | 2925 | 48% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3220 | 31 | 274 | 50% | 3218 | 64% |
|  |  | P1 | 3209 | 37 | 204 | 49% | 3221 | 54% |
|  |  | E1 | 3114 | 30 | 302 | 44% | 3164 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3109 | 30 | 302 | 50% | 3109 | 57% |
|  |  | P1 | 3065 | 39 | 184 | 48% | 3078 | 52% |
|  |  | E1 | 2979 | 30 | 322 | 42% | 3043 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2757 | 35 | 256 | 49% | 2761 | 38% |
|  |  | P1 | 2666 | 37 | 216 | 48% | 2677 | 43% |
|  |  | E1 | 2534 | 35 | 298 | 39% | 2653 | 26% |