# Engine: LunaChessEngine

Author: Daniele Marpino

Home: https://github.com/Spunc595/Luna-Chess-Engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2.0 | 2026-11-04 | 2781<sub>(+31) | 3131<sub>(-21) | 3254<sub>(+44) |  |
| 4.1.1 | 2026-11-02 | 2750<sub>(-11) | 3152<sub>(+27) | 3210<sub>(-3) |  |
| 4.1.0 | 2026-10-16 | 2761 | 3125 | 3213 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.2.0 | 2026-11-04 | 2811<sub>(+16) | 3136<sub>(+24) | 3218<sub>(+31) |  |
| 4.1.1 | 2026-11-02 | 2795<sub>(+49) | 3112<sub>(-20) | 3187<sub>(-23) |  |
| 4.1.0 | 2026-10-16 | 2746 | 3132 | 3210 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 4.1.0 | 2026-10-16 | 2746 | 3132 | 3210 |  |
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

Generated: 2026-11-30 05:40:18

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["4.1.0", "4.1.1", "4.2.0"]
  y-axis "Elo Rating" 2700 --> 3300
  line "E1: STC (8.0+0.08s)" [2761, 2750, 2781]
  line "E1: LTC (60.0+0.60s)" [3125, 3152, 3131]
  line "E1: VLTC (2m24s+1.12s)" [3213, 3210, 3254]
  line "P1: STC (8.0+0.08s)" [2746, 2795, 2811]
  line "P1: LTC (60.0+0.60s)" [3132, 3112, 3136]
  line "P1: VLTC (2m24s+1.12s)" [3210, 3187, 3218]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3218 | 36 | 196 | 49% | 3225 | 68% |
|  |  | E1 | 3254 | 25 | 414 | 48% | 3267 | 68% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3136 | 34 | 224 | 49% | 3144 | 61% |
|  |  | E1 | 3131 | 31 | 282 | 50% | 3131 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2811 | 37 | 228 | 48% | 2830 | 40% |
|  |  | E1 | 2781 | 31 | 328 | 48% | 2780 | 37% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3210 | 32 | 268 | 51% | 3205 | 59% |
|  |  | P1 | 3187 | 36 | 212 | 50% | 3193 | 58% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3112 | 37 | 206 | 52% | 3098 | 51% |
|  |  | E1 | 3152 | 37 | 200 | 51% | 3144 | 60% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2795 | 42 | 182 | 52% | 2776 | 36% |
|  |  | E1 | 2750 | 33 | 296 | 48% | 2769 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 4.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3210 | 38 | 190 | 52% | 3171 | 60% |
|  |  | E1 | 3213 | 32 | 280 | 56% | 3136 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3132 | 42 | 174 | 56% | 2975 | 48% |
|  |  | E1 | 3125 | 33 | 294 | 58% | 2975 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2746 | 38 | 240 | 54% | 2585 | 35% |
|  |  | E1 | 2761 | 34 | 298 | 57% | 2530 | 36% |