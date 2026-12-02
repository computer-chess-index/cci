# Engine: LunaChessEngine

Author: Daniele Marpino

Home: https://github.com/Spunc595/Luna-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2.0 | 2026-11-04 | 2778<sub>(+29) | 3131<sub>(-21) | 3255<sub>(+45) |  |
| 4.1.1 | 2026-11-02 | 2749<sub>(-10) | 3152<sub>(+27) | 3210<sub>(-2) |  |
| 4.1.0 | 2026-10-16 | 2759 | 3125 | 3212 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2.0 | 2026-11-04 | 2804<sub>(+14) | 3132<sub>(+27) | 3212<sub>(+31) |  |
| 4.1.1 | 2026-11-02 | 2790<sub>(+48) | 3105<sub>(-23) | 3181<sub>(-25) |  |
| 4.1.0 | 2026-10-16 | 2742 | 3128 | 3206 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.1.0 | 2026-10-16 | 2742 | 3128 | 3206 |  |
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

Generated: 2026-12-02 05:40:31

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.1.0", "4.1.1", "4.2.0"]
  y-axis "Elo Rating" 2700 --> 3300
  line "E1: STC (8.0+0.08s)" [2759, 2749, 2778]
  line "E1: LTC (60.0+0.60s)" [3125, 3152, 3131]
  line "E1: VLTC (2m24s+1.12s)" [3212, 3210, 3255]
  line "P1: STC (8.0+0.08s)" [2742, 2790, 2804]
  line "P1: LTC (60.0+0.60s)" [3128, 3105, 3132]
  line "P1: VLTC (2m24s+1.12s)" [3206, 3181, 3212]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3212 | 36 | 200 | 49% | 3221 | 69% |
|  |  | E1 | 3255 | 24 | 438 | 48% | 3267 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3132 | 34 | 224 | 49% | 3139 | 61% |
|  |  | E1 | 3131 | 30 | 298 | 50% | 3129 | 58% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2804 | 36 | 236 | 47% | 2824 | 41% |
|  |  | E1 | 2778 | 31 | 332 | 48% | 2778 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3181 | 35 | 216 | 49% | 3189 | 58% |
|  |  | E1 | 3210 | 32 | 268 | 51% | 3204 | 59% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3105 | 37 | 210 | 52% | 3094 | 52% |
|  |  | E1 | 3152 | 37 | 200 | 51% | 3144 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2790 | 41 | 186 | 52% | 2770 | 36% |
|  |  | E1 | 2749 | 33 | 296 | 48% | 2768 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3206 | 38 | 190 | 52% | 3167 | 60% |
|  |  | E1 | 3212 | 32 | 280 | 56% | 3136 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3128 | 42 | 174 | 56% | 2970 | 48% |
|  |  | E1 | 3125 | 33 | 294 | 58% | 2975 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2759 | 34 | 298 | 57% | 2530 | 36% |
|  |  | P1 | 2742 | 38 | 240 | 54% | 2580 | 35% |