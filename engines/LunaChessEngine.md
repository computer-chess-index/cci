# Engine: LunaChessEngine

Author: Daniele Marpino

Home: https://github.com/Spunc595/Luna-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2.0 | 2026-11-04 | 2726<sub>(+25) | 3077<sub>(-25) | 3204<sub>(+44) |  |
| 4.1.1 | 2026-11-02 | 2701<sub>(-11) | 3102<sub>(+27) | 3160<sub>(-3) |  |
| 4.1.0 | 2026-10-16 | 2712 | 3075 | 3163 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2.0 | 2026-11-04 | 2807<sub>(+11) | 3139<sub>(+34) | 3217<sub>(+31) |  |
| 4.1.1 | 2026-11-02 | 2796<sub>(+49) | 3105<sub>(-28) | 3186<sub>(-26) |  |
| 4.1.0 | 2026-10-16 | 2747 | 3133 | 3212 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.1.0 | 2026-10-16 | 2747 | 3133 | 3212 |  |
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

Generated: 2026-12-05 05:40:32

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.1.0", "4.1.1", "4.2.0"]
  y-axis "Elo Rating" 2700 --> 3300
  line "E1: STC (8.0+0.08s)" [2712, 2701, 2726]
  line "E1: LTC (60.0+0.60s)" [3075, 3102, 3077]
  line "E1: VLTC (2m24s+1.12s)" [3163, 3160, 3204]
  line "P1: STC (8.0+0.08s)" [2747, 2796, 2807]
  line "P1: LTC (60.0+0.60s)" [3133, 3105, 3139]
  line "P1: VLTC (2m24s+1.12s)" [3212, 3186, 3217]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3204 | 24 | 446 | 48% | 3217 | 67% |
|  |  | P1 | 3217 | 35 | 204 | 49% | 3225 | 68% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3077 | 29 | 310 | 50% | 3079 | 59% |
|  |  | P1 | 3139 | 33 | 236 | 49% | 3144 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2726 | 30 | 344 | 48% | 2732 | 38% |
|  |  | P1 | 2807 | 35 | 248 | 47% | 2830 | 41% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3186 | 35 | 216 | 49% | 3194 | 58% |
|  |  | E1 | 3160 | 31 | 272 | 51% | 3155 | 59% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3105 | 36 | 218 | 51% | 3100 | 52% |
|  |  | E1 | 3102 | 35 | 220 | 51% | 3094 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2796 | 40 | 194 | 52% | 2777 | 37% |
|  |  | E1 | 2701 | 33 | 296 | 48% | 2720 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3212 | 38 | 190 | 52% | 3171 | 60% |
|  |  | E1 | 3163 | 32 | 280 | 56% | 3087 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3133 | 42 | 174 | 56% | 2975 | 48% |
|  |  | E1 | 3075 | 33 | 294 | 58% | 2925 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2747 | 38 | 240 | 54% | 2585 | 35% |
|  |  | E1 | 2712 | 34 | 298 | 57% | 2485 | 36% |