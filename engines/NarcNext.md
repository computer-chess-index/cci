# Engine: NarcNext

Author: Madushan B. Dissanayake

Home: https://github.com/Madushan996/NARC-NEXT

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.1 | 2026-11-05 | 3125<sub>(-11) | 3349<sub>(-6) | 3398<sub>(-26) |  |
| 5.0 | 2026-11-02 | 3136<sub>(+393) | 3355<sub>(+254) | 3424<sub>(+222) |  |
| 4.1 | 2026-08-06 | 2743 | 3101 | 3202 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.1 | 2026-11-05 | 3209<sub>(+22) | 3417<sub>(+37) | 3430<sub>(+21) |  |
| 5.0 | 2026-11-02 | 3187<sub>(+390) | 3380<sub>(+221) | 3409<sub>(+151) |  |
| 4.1 | 2026-08-06 | 2797 | 3159 | 3258 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.1 | 2026-08-06 | 2871 | 3163 | 3281 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+NarcNext+<version>&body=###%20Engine%20name%0ANarcNext%0A%0A###%20Version%0A4.1" target="_blank">Submit new version</a>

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

Generated: 2026-12-05 12:57:15

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.1", "5.0", "5.1"]
  y-axis "Elo Rating" 2700 --> 3500
  line "E1: STC (8.0+0.08s)" [2743, 3136, 3125]
  line "E1: LTC (60.0+0.60s)" [3101, 3355, 3349]
  line "E1: VLTC (2m24s+1.12s)" [3202, 3424, 3398]
  line "P1: STC (8.0+0.08s)" [2797, 3187, 3209]
  line "P1: LTC (60.0+0.60s)" [3159, 3380, 3417]
  line "P1: VLTC (2m24s+1.12s)" [3258, 3409, 3430]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3430 | 45 | 114 | 50% | 3426 | 83% |
|  |  | E1 | 3398 | 29 | 282 | 52% | 3387 | 75% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3417 | 32 | 236 | 48% | 3433 | 73% |
|  |  | E1 | 3349 | 28 | 318 | 50% | 3347 | 71% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3209 | 33 | 234 | 49% | 3222 | 64% |
|  |  | E1 | 3125 | 26 | 394 | 50% | 3132 | 61% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3424 | 31 | 264 | 54% | 3391 | 72% |
|  |  | P1 | 3409 | 43 | 134 | 53% | 3391 | 72% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3355 | 28 | 340 | 54% | 3326 | 69% |
|  |  | P1 | 3380 | 32 | 246 | 56% | 3339 | 74% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3187 | 40 | 166 | 51% | 3173 | 60% |
|  |  | E1 | 3136 | 27 | 384 | 51% | 3105 | 58% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3281 | 30 | 308 | 51% | 3270 | 55% |
|  |  | P1 | 3258 | 31 | 276 | 48% | 3271 | 57% |
|  |  | E1 | 3202 | 27 | 378 | 47% | 3224 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3163 | 30 | 318 | 52% | 3150 | 54% |
|  |  | P1 | 3159 | 35 | 226 | 49% | 3166 | 56% |
|  |  | E1 | 3101 | 28 | 372 | 48% | 3114 | 47% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2871 | 28 | 392 | 50% | 2870 | 42% |
|  |  | P1 | 2797 | 37 | 236 | 46% | 2840 | 38% |
|  |  | E1 | 2743 | 29 | 386 | 45% | 2790 | 37% |