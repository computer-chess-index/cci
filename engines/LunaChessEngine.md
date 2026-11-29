# Engine: LunaChessEngine

Author: Daniele Marpino

Home: https://github.com/Spunc595/Luna-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2.0 | 2026-11-04 | 2780<sub>(+31) | 3131<sub>(-20) | 3255<sub>(+47) |  |
| 4.1.1 | 2026-11-02 | 2749<sub>(-10) | 3151<sub>(+27) | 3208<sub>(-4) |  |
| 4.1.0 | 2026-10-16 | 2759 | 3124 | 3212 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2.0 | 2026-11-04 | 2808<sub>(+16) | 3133<sub>(+25) | 3214<sub>(+29) |  |
| 4.1.1 | 2026-11-02 | 2792<sub>(+49) | 3108<sub>(-21) | 3185<sub>(-23) |  |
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

Generated: 2026-11-29 05:40:09

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.1.0", "4.1.1", "4.2.0"]
  y-axis "Elo Rating" 2700 --> 3300
  line "E1: STC (8.0+0.08s)" [2759, 2749, 2780]
  line "E1: LTC (60.0+0.60s)" [3124, 3151, 3131]
  line "E1: VLTC (2m24s+1.12s)" [3212, 3208, 3255]
  line "P1: STC (8.0+0.08s)" [2743, 2792, 2808]
  line "P1: LTC (60.0+0.60s)" [3129, 3108, 3133]
  line "P1: VLTC (2m24s+1.12s)" [3208, 3185, 3214]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3214 | 36 | 196 | 49% | 3222 | 68% |
|  |  | E1 | 3255 | 25 | 410 | 48% | 3267 | 69% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3133 | 34 | 224 | 49% | 3140 | 61% |
|  |  | E1 | 3131 | 31 | 282 | 50% | 3129 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2808 | 37 | 228 | 48% | 2827 | 40% |
|  |  | E1 | 2780 | 31 | 328 | 48% | 2778 | 37% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3185 | 36 | 212 | 50% | 3190 | 58% |
|  |  | E1 | 3208 | 32 | 264 | 51% | 3204 | 59% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3108 | 37 | 206 | 52% | 3094 | 51% |
|  |  | E1 | 3151 | 37 | 192 | 51% | 3143 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2792 | 42 | 182 | 52% | 2773 | 36% |
|  |  | E1 | 2749 | 33 | 296 | 48% | 2768 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3212 | 32 | 280 | 56% | 3136 | 55% |
|  |  | P1 | 3208 | 38 | 190 | 52% | 3168 | 60% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3124 | 33 | 294 | 58% | 2975 | 45% |
|  |  | P1 | 3129 | 42 | 174 | 56% | 2973 | 48% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2759 | 34 | 298 | 57% | 2529 | 36% |
|  |  | P1 | 2743 | 38 | 240 | 54% | 2583 | 35% |