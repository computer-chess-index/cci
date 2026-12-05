# Engine: Bagatur

Author: Krasimir Topchiyski

Home: https://github.com/bagaturchess/Bagatur

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.5c | 2026-05-30 | 1700<sub>(-43) | 3159<sub>(+24) | 3294<sub>(+31) |  |
| 5.5 | 2026-05-03 | 1743 | 3135 | 3263 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.5c | 2026-05-30 | 2593<sub>(+355) | 3235<sub>(+25) | 3341<sub>(-10) |  |
| 5.5 | 2026-05-03 | 2238 | 3210 | 3351 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.5c | 2026-05-30 | 2938<sub>(-13) | 3249<sub>(-21) | 3317<sub>(-27) |  |
| 5.5 | 2026-05-03 | 2951 | 3270 | 3344 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Bagatur+<version>&body=###%20Engine%20name%0ABagatur%0A%0A###%20Version%0A5.5c" target="_blank">Submit new version</a>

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

Generated: 2026-12-05 08:11:54

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["5.5", "5.5c"]
  y-axis "Elo Rating" 1700 --> 3400
  line "E1: STC (8.0+0.08s)" [1743, 1700]
  line "E1: LTC (60.0+0.60s)" [3135, 3159]
  line "E1: VLTC (2m24s+1.12s)" [3263, 3294]
  line "P1: STC (8.0+0.08s)" [2238, 2593]
  line "P1: LTC (60.0+0.60s)" [3210, 3235]
  line "P1: VLTC (2m24s+1.12s)" [3351, 3341]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["5.5", "5.5c"]
  y-axis "Elo Rating" 2900 --> 3400
  line "T1: STC (8.0+0.08s)" [2951, 2938]
  line "T1: LTC (60.0+0.60s)" [3270, 3249]
  line "T1: VLTC (2m24s+1.12s)" [3344, 3317]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.5c | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 3317 | 25 | 414 | 49% | 3325 | 69% |
|  |  | P1 | 3341 | 31 | 302 | 54% | 3208 | 56% |
|  |  | E1 | 3294 | 26 | 420 | 54% | 3200 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3249 | 25 | 416 | 50% | 3248 | 60% |
|  |  | P1 | 3235 | 29 | 360 | 52% | 3155 | 53% |
|  |  | E1 | 3159 | 23 | 598 | 57% | 2957 | 47% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2938 | 25 | 484 | 49% | 2944 | 41% |
|  |  | P1 | 2593 | 32 | 364 | 52% | 2568 | 17% |
|  |  | E1 | 1700 | 26 | 678 | 61% | 1551 | 6% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.5 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3351 | 63 | 80 | 65% | 3108 | 53% |
|  |  | E1 | 3263 | 45 | 132 | 51% | 3255 | 62% |
|  |  | T1 | 3344 | 26 | 402 | 49% | 3353 | 65% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3135 | 41 | 186 | 47% | 3151 | 38% |
|  |  | T1 | 3270 | 25 | 444 | 50% | 3267 | 56% |
|  |  | P1 | 3210 | 52 | 106 | 60% | 3090 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1743 | 46 | 186 | 50% | 1797 | 19% |
|  |  | T1 | 2951 | 28 | 388 | 49% | 2944 | 39% |
|  |  | P1 | 2238 | 68 | 90 | 42% | 2329 | 10% |