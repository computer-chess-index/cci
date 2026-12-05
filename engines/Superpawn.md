# Engine: Superpawn

Author: John Byrd

Home: https://github.com/johnwbyrd/superpawn

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.2 | 2026-11-08 | 3154<sub>(+197) | 3375<sub>(+117) | 3424<sub>(+92) |  |
| 1.9.1 | 2026-10-18 | 2957<sub>(+210) | 3258<sub>(+187) | 3332<sub>(+195) |  |
| 1.9.0 | 2026-10-16 | 2747 | 3071 | 3137 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.2 | 2026-11-08 | 3193<sub>(+149) | 3378<sub>(+77) | 3459<sub>(+116) |  |
| 1.9.1 | 2026-10-18 | 3044<sub>(+178) | 3301<sub>(+154) | 3343<sub>(+131) |  |
| 1.9.0 | 2026-10-16 | 2866 | 3147 | 3212 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.0 | 2026-10-16 | 2866 | 3147 | 3212 |  |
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

Generated: 2026-12-05 05:44:07

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.9.0", "1.9.1", "1.9.2"]
  y-axis "Elo Rating" 2700 --> 3500
  line "E1: STC (8.0+0.08s)" [2747, 2957, 3154]
  line "E1: LTC (60.0+0.60s)" [3071, 3258, 3375]
  line "E1: VLTC (2m24s+1.12s)" [3137, 3332, 3424]
  line "P1: STC (8.0+0.08s)" [2866, 3044, 3193]
  line "P1: LTC (60.0+0.60s)" [3147, 3301, 3378]
  line "P1: VLTC (2m24s+1.12s)" [3212, 3343, 3459]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3459 | 30 | 278 | 53% | 3437 | 76% |
|  |  | E1 | 3424 | 30 | 282 | 51% | 3417 | 74% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3378 | 38 | 164 | 51% | 3372 | 75% |
|  |  | E1 | 3375 | 24 | 426 | 53% | 3356 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3154 | 27 | 366 | 53% | 3131 | 57% |
|  |  | P1 | 3193 | 30 | 290 | 51% | 3186 | 62% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3343 | 35 | 214 | 52% | 3332 | 63% |
|  |  | E1 | 3332 | 27 | 366 | 52% | 3321 | 64% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3301 | 32 | 260 | 49% | 3308 | 59% |
|  |  | E1 | 3258 | 29 | 322 | 52% | 3241 | 57% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3044 | 39 | 192 | 49% | 3047 | 45% |
|  |  | E1 | 2957 | 27 | 420 | 53% | 2932 | 39% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3137 | 34 | 292 | 55% | 2984 | 40% |
|  |  | P1 | 3212 | 43 | 194 | 60% | 2978 | 39% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3071 | 42 | 214 | 62% | 2782 | 34% |
|  |  | P1 | 3147 | 50 | 150 | 62% | 2832 | 32% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2747 | 42 | 220 | 61% | 2500 | 26% |
|  |  | P1 | 2866 | 47 | 176 | 58% | 2647 | 26% |