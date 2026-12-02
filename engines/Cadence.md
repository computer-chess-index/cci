# Engine: Cadence

Author: Michael Grounds

Home: https://github.com/grounzero/cadence

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-25 | 2971<sub>(+730) | 3200<sub>(+554) | 3336<sub>(+664) |  |
| 0.6.0 | 2026-11-14 | 2241 | 2646 | 2672 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-25 | 2947<sub>(+725) | 3201<sub>(+547) | 3308<sub>(+642) |  |
| 0.6.0 | 2026-11-14 | 2222 | 2654 | 2666 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-14 | 2222 | 2654 | 2666 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Cadence+<version>&body=###%20Engine%20name%0ACadence%0A%0A###%20Version%0A0.7.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-02 05:36:47

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.6.0", "0.7.0"]
  y-axis "Elo Rating" 2200 --> 3400
  line "E1: STC (8.0+0.08s)" [2241, 2971]
  line "E1: LTC (60.0+0.60s)" [2646, 3200]
  line "E1: VLTC (2m24s+1.12s)" [2672, 3336]
  line "P1: STC (8.0+0.08s)" [2222, 2947]
  line "P1: LTC (60.0+0.60s)" [2654, 3201]
  line "P1: VLTC (2m24s+1.12s)" [2666, 3308]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3336 | 29 | 322 | 50% | 3325 | 66% |
|  |  | P1 | 3308 | 50 | 108 | 53% | 3264 | 61% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3200 | 33 | 264 | 56% | 3137 | 55% |
|  |  | P1 | 3201 | 36 | 220 | 58% | 3128 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2947 | 40 | 184 | 57% | 2863 | 50% |
|  |  | E1 | 2971 | 33 | 284 | 57% | 2892 | 46% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2666 | 43 | 188 | 57% | 2595 | 26% |
|  |  | E1 | 2672 | 46 | 160 | 52% | 2655 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2654 | 41 | 200 | 54% | 2610 | 27% |
|  |  | E1 | 2646 | 39 | 224 | 50% | 2645 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2222 | 44 | 184 | 46% | 2271 | 21% |
|  |  | E1 | 2241 | 41 | 206 | 50% | 2246 | 27% |