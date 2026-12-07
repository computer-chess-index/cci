# Engine: Bagatur

Author: Krasimir Topchiyski

Home: https://github.com/bagaturchess/Bagatur

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.5c | 2026-05-30 | 1701<sub>(-41) | 3159<sub>(+23) | 3294<sub>(+30) |  |
| 5.5 | 2026-05-03 | 1742 | 3136 | 3264 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.5c | 2026-05-30 | 2595<sub>(+355) | 3239<sub>(+29) | 3343<sub>(-10) |  |
| 5.5 | 2026-05-03 | 2240 | 3210 | 3353 |  |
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

Generated: 2026-12-07 05:45:51

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["5.5", "5.5c"]
  y-axis "Elo Rating" 1700 --> 3400
  line "E1: STC (8.0+0.08s)" [1742, 1701]
  line "E1: LTC (60.0+0.60s)" [3136, 3159]
  line "E1: VLTC (2m24s+1.12s)" [3264, 3294]
  line "P1: STC (8.0+0.08s)" [2240, 2595]
  line "P1: LTC (60.0+0.60s)" [3210, 3239]
  line "P1: VLTC (2m24s+1.12s)" [3353, 3343]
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
|  |  | P1 | 3343 | 31 | 310 | 54% | 3213 | 56% |
|  |  | E1 | 3294 | 26 | 428 | 54% | 3202 | 56% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3249 | 25 | 416 | 50% | 3248 | 60% |
|  |  | P1 | 3239 | 28 | 368 | 52% | 3160 | 54% |
|  |  | E1 | 3159 | 23 | 614 | 57% | 2962 | 47% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2595 | 32 | 368 | 52% | 2570 | 17% |
|  |  | E1 | 1701 | 26 | 682 | 61% | 1553 | 6% |
|  |  | T1 | 2938 | 25 | 484 | 49% | 2944 | 41% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 5.5 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3264 | 45 | 132 | 51% | 3256 | 62% |
|  |  | T1 | 3344 | 26 | 402 | 49% | 3353 | 65% |
|  |  | P1 | 3353 | 63 | 80 | 65% | 3112 | 53% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 3270 | 25 | 444 | 50% | 3267 | 56% |
|  |  | P1 | 3210 | 51 | 110 | 60% | 3100 | 61% |
|  |  | E1 | 3136 | 41 | 190 | 47% | 3152 | 38% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2951 | 28 | 388 | 49% | 2944 | 39% |
|  |  | P1 | 2240 | 68 | 90 | 42% | 2331 | 10% |
|  |  | E1 | 1742 | 46 | 186 | 50% | 1796 | 19% |