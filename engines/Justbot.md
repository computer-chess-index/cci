# Engine: Justbot

Author: Hassan Fakih

Home: https://github.com/HasanFakih21/JustBot

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-25 | 3372<sub>(+46) | 3567<sub>(+43) | 3621<sub>(+56) |  |
| 0.5.0 | 2026-09-24 | 3326<sub>(+374) | 3524<sub>(+287) | 3565<sub>(+267) |  |
| 0.3.0 | 2026-07-19 | 2952 | 3237 | 3298 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-25 | 3448<sub>(+49) | 3605<sub>(+57) | 3588<sub>(+20) |  |
| 0.5.0 | 2026-09-24 | 3399<sub>(+359) | 3548<sub>(+258) | 3568<sub>(+232) |  |
| 0.3.0 | 2026-07-19 | 3040 | 3290 | 3336 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.5.0 | 2026-09-24 | 3382<sub>(+84) | 3542<sub>(+86) | 3552<sub>(+28) |  |
| 0.4.0 | 2026-08-11 | 3298<sub>(+231) | 3456<sub>(+178) | 3524<sub>(+192) |  |
| 0.3.0 | 2026-07-19 | 3067<sub>(+484) | 3278<sub>(+380) | 3332<sub>(+365) |  |
| 0.2.0 | 2026-06-24 | 2583<sub>(+555) | 2898<sub>(+577) | 2967<sub>(+550) |  |
| 0.1.0 | 2026-06-09 | 2028 | 2321 | 2417 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Justbot+<version>&body=###%20Engine%20name%0AJustbot%0A%0A###%20Version%0A0.5.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-05 08:17:29

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.3.0", "0.5.0", "0.6.0"]
  y-axis "Elo Rating" 2900 --> 3700
  line "E1: STC (8.0+0.08s)" [2952, 3326, 3372]
  line "E1: LTC (60.0+0.60s)" [3237, 3524, 3567]
  line "E1: VLTC (2m24s+1.12s)" [3298, 3565, 3621]
  line "P1: STC (8.0+0.08s)" [3040, 3399, 3448]
  line "P1: LTC (60.0+0.60s)" [3290, 3548, 3605]
  line "P1: VLTC (2m24s+1.12s)" [3336, 3568, 3588]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.1.0", "0.2.0", "0.3.0", "0.4.0", "0.5.0"]
  y-axis "Elo Rating" 2000 --> 3600
  line "T1: STC (8.0+0.08s)" [2028, 2583, 3067, 3298, 3382]
  line "T1: LTC (60.0+0.60s)" [2321, 2898, 3278, 3456, 3542]
  line "T1: VLTC (2m24s+1.12s)" [2417, 2967, 3332, 3524, 3552]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3621 | 39 | 150 | 50% | 3621 | 88% |
|  |  | P1 | 3588 | 105 | 20 | 53% | 3569 | 85% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3567 | 46 | 108 | 51% | 3559 | 86% |
|  |  | P1 | 3605 | 76 | 40 | 55% | 3572 | 80% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3448 | 33 | 228 | 53% | 3426 | 77% |
|  |  | E1 | 3372 | 25 | 400 | 52% | 3360 | 72% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3552 | 36 | 178 | 52% | 3542 | 88% |
|  |  | P1 | 3568 | 45 | 116 | 53% | 3542 | 79% |
|  |  | E1 | 3565 | 31 | 246 | 51% | 3559 | 79% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3542 | 31 | 244 | 55% | 3511 | 83% |
|  |  | P1 | 3548 | 35 | 188 | 53% | 3529 | 83% |
|  |  | E1 | 3524 | 30 | 268 | 51% | 3515 | 81% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3382 | 36 | 194 | 53% | 3364 | 74% |
|  |  | P1 | 3399 | 37 | 178 | 51% | 3387 | 74% |
|  |  | E1 | 3326 | 25 | 396 | 51% | 3317 | 68% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3524 | 81 | 36 | 56% | 3482 | 78% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3456 | 66 | 56 | 51% | 3445 | 73% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3298 | 59 | 76 | 47% | 3316 | 62% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3332 | 26 | 376 | 53% | 3310 | 65% |
|  |  | P1 | 3336 | 36 | 208 | 51% | 3328 | 62% |
|  |  | E1 | 3298 | 27 | 350 | 50% | 3294 | 65% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3278 | 27 | 352 | 50% | 3275 | 68% |
|  |  | P1 | 3290 | 32 | 252 | 50% | 3293 | 70% |
|  |  | E1 | 3237 | 28 | 340 | 50% | 3240 | 63% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3067 | 27 | 384 | 51% | 3059 | 50% |
|  |  | P1 | 3040 | 34 | 242 | 48% | 3066 | 51% |
|  |  | E1 | 2952 | 27 | 400 | 45% | 2989 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2967 | 37 | 212 | 50% | 2957 | 50% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2898 | 32 | 296 | 47% | 2917 | 42% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2583 | 36 | 252 | 46% | 2622 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2417 | 36 | 278 | 49% | 2438 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2321 | 35 | 284 | 49% | 2327 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2028 | 37 | 266 | 48% | 2041 | 21% |