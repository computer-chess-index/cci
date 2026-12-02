# Engine: Superpawn

Author: John Byrd

Home: https://github.com/johnwbyrd/superpawn

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.2 | 2026-11-08 | 3200<sub>(+196) | 3424<sub>(+114) | 3475<sub>(+93) |  |
| 1.9.1 | 2026-10-18 | 3004<sub>(+209) | 3310<sub>(+190) | 3382<sub>(+195) |  |
| 1.9.0 | 2026-10-16 | 2795 | 3120 | 3187 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.2 | 2026-11-08 | 3191<sub>(+149) | 3370<sub>(+72) | 3455<sub>(+116) |  |
| 1.9.1 | 2026-10-18 | 3042<sub>(+181) | 3298<sub>(+157) | 3339<sub>(+133) |  |
| 1.9.0 | 2026-10-16 | 2861 | 3141 | 3206 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.9.0 | 2026-10-16 | 2861 | 3141 | 3206 |  |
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

Generated: 2026-12-02 05:44:09

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.9.0", "1.9.1", "1.9.2"]
  y-axis "Elo Rating" 2700 --> 3500
  line "E1: STC (8.0+0.08s)" [2795, 3004, 3200]
  line "E1: LTC (60.0+0.60s)" [3120, 3310, 3424]
  line "E1: VLTC (2m24s+1.12s)" [3187, 3382, 3475]
  line "P1: STC (8.0+0.08s)" [2861, 3042, 3191]
  line "P1: LTC (60.0+0.60s)" [3141, 3298, 3370]
  line "P1: VLTC (2m24s+1.12s)" [3206, 3339, 3455]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.2 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3455 | 30 | 278 | 53% | 3432 | 76% |
|  |  | E1 | 3475 | 30 | 274 | 51% | 3465 | 73% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3370 | 41 | 144 | 51% | 3366 | 76% |
|  |  | E1 | 3424 | 25 | 402 | 53% | 3405 | 69% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3191 | 31 | 282 | 51% | 3181 | 62% |
|  |  | E1 | 3200 | 28 | 346 | 53% | 3179 | 57% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3382 | 27 | 362 | 52% | 3371 | 64% |
|  |  | P1 | 3339 | 35 | 214 | 52% | 3328 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3310 | 29 | 318 | 53% | 3291 | 57% |
|  |  | P1 | 3298 | 32 | 256 | 49% | 3303 | 59% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3042 | 40 | 180 | 50% | 3043 | 45% |
|  |  | E1 | 3004 | 27 | 416 | 53% | 2979 | 39% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3206 | 43 | 194 | 60% | 2974 | 39% |
|  |  | E1 | 3187 | 34 | 292 | 55% | 3032 | 40% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3141 | 50 | 150 | 62% | 2827 | 32% |
|  |  | E1 | 3120 | 42 | 214 | 62% | 2831 | 34% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2861 | 47 | 176 | 58% | 2642 | 26% |
|  |  | E1 | 2795 | 42 | 220 | 61% | 2545 | 26% |