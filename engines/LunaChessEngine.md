# Engine: LunaChessEngine

Author: Daniele Marpino

Home: https://github.com/Spunc595/Luna-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2.0 | 2026-11-04 | 2726<sub>(+23) | 3078<sub>(-23) | 3205<sub>(+43) |  |
| 4.1.1 | 2026-11-02 | 2703<sub>(-11) | 3101<sub>(+26) | 3162<sub>(-1) |  |
| 4.1.0 | 2026-10-16 | 2714 | 3075 | 3163 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2.0 | 2026-11-04 | 2813<sub>(+12) | 3137<sub>(+29) | 3221<sub>(+32) |  |
| 4.1.1 | 2026-11-02 | 2801<sub>(+51) | 3108<sub>(-29) | 3189<sub>(-25) |  |
| 4.1.0 | 2026-10-16 | 2750 | 3137 | 3214 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.1.0 | 2026-10-16 | 2750 | 3137 | 3214 |  |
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

Generated: 2026-12-07 06:43:38

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.1.0", "4.1.1", "4.2.0"]
  y-axis "Elo Rating" 2700 --> 3300
  line "E1: STC (8.0+0.08s)" [2714, 2703, 2726]
  line "E1: LTC (60.0+0.60s)" [3075, 3101, 3078]
  line "E1: VLTC (2m24s+1.12s)" [3163, 3162, 3205]
  line "P1: STC (8.0+0.08s)" [2750, 2801, 2813]
  line "P1: LTC (60.0+0.60s)" [3137, 3108, 3137]
  line "P1: VLTC (2m24s+1.12s)" [3214, 3189, 3221]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3205 | 24 | 450 | 48% | 3217 | 67% |
|  |  | P1 | 3221 | 35 | 204 | 49% | 3229 | 68% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3078 | 29 | 314 | 50% | 3081 | 59% |
|  |  | P1 | 3137 | 32 | 252 | 49% | 3148 | 62% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2726 | 30 | 344 | 48% | 2732 | 38% |
|  |  | P1 | 2813 | 35 | 256 | 47% | 2834 | 41% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3189 | 35 | 220 | 49% | 3197 | 59% |
|  |  | E1 | 3162 | 31 | 272 | 51% | 3155 | 59% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3108 | 35 | 230 | 51% | 3104 | 53% |
|  |  | E1 | 3101 | 34 | 228 | 50% | 3096 | 61% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2801 | 40 | 198 | 53% | 2781 | 36% |
|  |  | E1 | 2703 | 33 | 296 | 48% | 2720 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3214 | 38 | 190 | 52% | 3175 | 60% |
|  |  | E1 | 3163 | 32 | 280 | 56% | 3087 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3137 | 42 | 174 | 56% | 2979 | 48% |
|  |  | E1 | 3075 | 33 | 294 | 58% | 2927 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2750 | 38 | 240 | 54% | 2588 | 35% |
|  |  | E1 | 2714 | 34 | 298 | 57% | 2487 | 36% |