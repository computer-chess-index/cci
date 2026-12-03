# Engine: LunaChessEngine

Author: Daniele Marpino

Home: https://github.com/Spunc595/Luna-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2.0 | 2026-11-04 | 2774<sub>(+28) | 3124<sub>(-24) | 3251<sub>(+45) |  |
| 4.1.1 | 2026-11-02 | 2746<sub>(-11) | 3148<sub>(+27) | 3206<sub>(-3) |  |
| 4.1.0 | 2026-10-16 | 2757 | 3121 | 3209 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2.0 | 2026-11-04 | 2805<sub>(+13) | 3136<sub>(+35) | 3213<sub>(+31) |  |
| 4.1.1 | 2026-11-02 | 2792<sub>(+49) | 3101<sub>(-28) | 3182<sub>(-26) |  |
| 4.1.0 | 2026-10-16 | 2743 | 3129 | 3208 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.1.0 | 2026-10-16 | 2743 | 3129 | 3208 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+LunaChessEngine+<version>&body=###%20Engine%20name%0ALunaChessEngine%0A%0A###%20Version%0A4.2.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-03 05:40:59

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.1.0", "4.1.1", "4.2.0"]
  y-axis "Elo Rating" 2700 --> 3300
  line "E1: STC (8.0+0.08s)" [2757, 2746, 2774]
  line "E1: LTC (60.0+0.60s)" [3121, 3148, 3124]
  line "E1: VLTC (2m24s+1.12s)" [3209, 3206, 3251]
  line "P1: STC (8.0+0.08s)" [2743, 2792, 2805]
  line "P1: LTC (60.0+0.60s)" [3129, 3101, 3136]
  line "P1: VLTC (2m24s+1.12s)" [3208, 3182, 3213]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3213 | 35 | 204 | 49% | 3222 | 68% |
|  |  | E1 | 3251 | 24 | 446 | 48% | 3263 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3136 | 34 | 228 | 49% | 3140 | 61% |
|  |  | E1 | 3124 | 30 | 302 | 50% | 3127 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2805 | 36 | 236 | 47% | 2827 | 41% |
|  |  | E1 | 2774 | 31 | 332 | 48% | 2774 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3206 | 31 | 272 | 51% | 3201 | 59% |
|  |  | P1 | 3182 | 35 | 216 | 49% | 3190 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3101 | 36 | 218 | 51% | 3096 | 52% |
|  |  | E1 | 3148 | 36 | 212 | 51% | 3140 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2792 | 41 | 186 | 52% | 2773 | 36% |
|  |  | E1 | 2746 | 33 | 296 | 48% | 2763 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3208 | 38 | 190 | 52% | 3168 | 60% |
|  |  | E1 | 3209 | 32 | 280 | 56% | 3133 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3129 | 42 | 174 | 56% | 2971 | 48% |
|  |  | E1 | 3121 | 33 | 294 | 58% | 2973 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2743 | 38 | 240 | 54% | 2583 | 35% |
|  |  | E1 | 2757 | 34 | 298 | 57% | 2526 | 36% |