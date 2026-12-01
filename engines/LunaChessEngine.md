# Engine: LunaChessEngine

Author: Daniele Marpino

Home: https://github.com/Spunc595/Luna-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2.0 | 2026-11-04 | 2780<sub>(+30) | 3132<sub>(-20) | 3255<sub>(+43) |  |
| 4.1.1 | 2026-11-02 | 2750<sub>(-11) | 3152<sub>(+27) | 3212<sub>(-1) |  |
| 4.1.0 | 2026-10-16 | 2761 | 3125 | 3213 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2.0 | 2026-11-04 | 2809<sub>(+16) | 3135<sub>(+25) | 3214<sub>(+31) |  |
| 4.1.1 | 2026-11-02 | 2793<sub>(+48) | 3110<sub>(-21) | 3183<sub>(-26) |  |
| 4.1.0 | 2026-10-16 | 2745 | 3131 | 3209 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.1.0 | 2026-10-16 | 2745 | 3131 | 3209 |  |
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

Generated: 2026-12-01 05:40:24

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.1.0", "4.1.1", "4.2.0"]
  y-axis "Elo Rating" 2700 --> 3300
  line "E1: STC (8.0+0.08s)" [2761, 2750, 2780]
  line "E1: LTC (60.0+0.60s)" [3125, 3152, 3132]
  line "E1: VLTC (2m24s+1.12s)" [3213, 3212, 3255]
  line "P1: STC (8.0+0.08s)" [2745, 2793, 2809]
  line "P1: LTC (60.0+0.60s)" [3131, 3110, 3135]
  line "P1: VLTC (2m24s+1.12s)" [3209, 3183, 3214]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3214 | 36 | 200 | 49% | 3224 | 69% |
|  |  | E1 | 3255 | 25 | 426 | 48% | 3267 | 68% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3135 | 34 | 224 | 49% | 3143 | 61% |
|  |  | E1 | 3132 | 31 | 282 | 50% | 3132 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2809 | 37 | 228 | 48% | 2828 | 40% |
|  |  | E1 | 2780 | 31 | 332 | 48% | 2780 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3183 | 35 | 216 | 49% | 3191 | 58% |
|  |  | E1 | 3212 | 32 | 268 | 51% | 3205 | 59% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3110 | 37 | 206 | 52% | 3097 | 51% |
|  |  | E1 | 3152 | 37 | 200 | 51% | 3144 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2793 | 42 | 182 | 52% | 2774 | 36% |
|  |  | E1 | 2750 | 33 | 296 | 48% | 2768 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3209 | 38 | 190 | 52% | 3170 | 60% |
|  |  | E1 | 3213 | 32 | 280 | 56% | 3137 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3131 | 42 | 174 | 56% | 2973 | 48% |
|  |  | E1 | 3125 | 33 | 294 | 58% | 2977 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2745 | 38 | 240 | 54% | 2583 | 35% |
|  |  | E1 | 2761 | 34 | 298 | 57% | 2530 | 36% |