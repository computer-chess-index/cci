# Engine: Owen

Author: Hemesh Kasukurthy

Home: https://github.com/HSR-projects/Owen

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.1.0 | 2026-09-19 | 342<sub>(-1714) | 405<sub>(-2282) | 444<sub>(-2355) |  |
| 1.0.0 | 2026-06-20 | 2056 | 2687 | 2799 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.1.0 | 2026-09-19 | 290<sub>(-1878) | 315<sub>(-2417) | 344<sub>(-2499) |  |
| 1.0.0 | 2026-06-20 | 2168 | 2732 | 2843 |  |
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

Generated: 2026-12-07 06:58:51

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.0", "2.1.0"]
  y-axis "Elo Rating" 200 --> 2900
  line "E1: STC (8.0+0.08s)" [2056, 342]
  line "E1: LTC (60.0+0.60s)" [2687, 405]
  line "E1: VLTC (2m24s+1.12s)" [2799, 444]
  line "P1: STC (8.0+0.08s)" [2168, 290]
  line "P1: LTC (60.0+0.60s)" [2732, 315]
  line "P1: VLTC (2m24s+1.12s)" [2843, 344]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 344 | 66 | 160 | 18% | 1418 | 15% |
|  |  | E1 | 444 | 47 | 266 | 23% | 1108 | 17% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 315 | 62 | 144 | 23% | 1165 | 23% |
|  |  | E1 | 405 | 45 | 230 | 40% | 786 | 23% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 290 | 67 | 108 | 28% | 894 | 23% |
|  |  | E1 | 342 | 37 | 268 | 45% | 477 | 37% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2799 | 27 | 396 | 47% | 2827 | 49% |
|  |  | T1 | 2898 | 26 | 434 | 47% | 2923 | 48% |
|  |  | P1 | 2843 | 33 | 262 | 48% | 2857 | 50% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2687 | 29 | 362 | 46% | 2709 | 46% |
|  |  | T1 | 2776 | 30 | 336 | 47% | 2796 | 46% |
|  |  | P1 | 2732 | 35 | 242 | 49% | 2745 | 50% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2056 | 30 | 344 | 43% | 2129 | 43% |
|  |  | T1 | 2261 | 25 | 456 | 47% | 2288 | 48% |
|  |  | P1 | 2168 | 37 | 224 | 46% | 2215 | 46% |