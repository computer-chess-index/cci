# Engine: Superpawn

Author: John Byrd

Home: https://github.com/johnwbyrd/superpawn

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.2 | 2026-11-08 | 3201<sub>(+197) | 3425<sub>(+113) | 3471<sub>(+89) |  |
| 1.9.1 | 2026-10-18 | 3004<sub>(+208) | 3312<sub>(+191) | 3382<sub>(+195) |  |
| 1.9.0 | 2026-10-16 | 2796 | 3121 | 3187 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.2 | 2026-11-08 | 3197<sub>(+150) | 3375<sub>(+74) | 3459<sub>(+115) |  |
| 1.9.1 | 2026-10-18 | 3047<sub>(+181) | 3301<sub>(+155) | 3344<sub>(+134) |  |
| 1.9.0 | 2026-10-16 | 2866 | 3146 | 3210 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.0 | 2026-10-16 | 2866 | 3146 | 3210 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Superpawn+<version>&body=###%20Engine%20name%0ASuperpawn%0A%0A###%20Version%0A1.9.2" target="_blank">Submit new version</a>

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

Generated: 2026-11-30 05:43:55

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.9.0", "1.9.1", "1.9.2"]
  y-axis "Elo Rating" 2700 --> 3500
  line "E1: STC (8.0+0.08s)" [2796, 3004, 3201]
  line "E1: LTC (60.0+0.60s)" [3121, 3312, 3425]
  line "E1: VLTC (2m24s+1.12s)" [3187, 3382, 3471]
  line "P1: STC (8.0+0.08s)" [2866, 3047, 3197]
  line "P1: LTC (60.0+0.60s)" [3146, 3301, 3375]
  line "P1: VLTC (2m24s+1.12s)" [3210, 3344, 3459]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3459 | 30 | 278 | 53% | 3437 | 76% |
|  |  | E1 | 3471 | 31 | 254 | 51% | 3465 | 72% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3375 | 41 | 144 | 51% | 3371 | 76% |
|  |  | E1 | 3425 | 25 | 398 | 53% | 3405 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3197 | 31 | 270 | 51% | 3185 | 61% |
|  |  | E1 | 3201 | 28 | 342 | 53% | 3179 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3344 | 35 | 210 | 52% | 3332 | 62% |
|  |  | E1 | 3382 | 27 | 350 | 52% | 3371 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3312 | 30 | 314 | 53% | 3290 | 56% |
|  |  | P1 | 3301 | 33 | 248 | 49% | 3308 | 59% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3004 | 28 | 412 | 53% | 2979 | 39% |
|  |  | P1 | 3047 | 40 | 180 | 50% | 3048 | 45% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3210 | 43 | 194 | 60% | 2978 | 39% |
|  |  | E1 | 3187 | 34 | 292 | 55% | 3032 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3146 | 50 | 150 | 62% | 2831 | 32% |
|  |  | E1 | 3121 | 42 | 214 | 62% | 2831 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2866 | 47 | 176 | 58% | 2646 | 26% |
|  |  | E1 | 2796 | 42 | 220 | 61% | 2545 | 26% |