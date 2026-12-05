# Engine: Ariadne

Author: Liam Galvin

Home: https://github.com/liamg/ariadne

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-08-29 | 2074<sub>(+199) | 2395<sub>(+257) | 2520<sub>(+313) |  |
| 0.4.0 | 2026-08-16 | 1875 | 2138 | 2207 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-08-29 | 2118<sub>(+210) | 2417<sub>(+229) | 2547<sub>(+288) |  |
| 0.4.0 | 2026-08-16 | 1908 | 2188 | 2259 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-08-29 | 2203<sub>(+240) | 2493<sub>(+238) | 2607<sub>(+266) |  |
| 0.4.0 | 2026-08-16 | 1963 | 2255 | 2341 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Ariadne+<version>&body=###%20Engine%20name%0AAriadne%0A%0A###%20Version%0A0.6.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-05 08:11:29

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.4.0", "0.6.0"]
  y-axis "Elo Rating" 1800 --> 2600
  line "E1: STC (8.0+0.08s)" [1875, 2074]
  line "E1: LTC (60.0+0.60s)" [2138, 2395]
  line "E1: VLTC (2m24s+1.12s)" [2207, 2520]
  line "P1: STC (8.0+0.08s)" [1908, 2118]
  line "P1: LTC (60.0+0.60s)" [2188, 2417]
  line "P1: VLTC (2m24s+1.12s)" [2259, 2547]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.4.0", "0.6.0"]
  y-axis "Elo Rating" 1900 --> 2700
  line "T1: STC (8.0+0.08s)" [1963, 2203]
  line "T1: LTC (60.0+0.60s)" [2255, 2493]
  line "T1: VLTC (2m24s+1.12s)" [2341, 2607]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2547 | 33 | 314 | 46% | 2606 | 27% |
|  |  | E1 | 2520 | 25 | 536 | 48% | 2549 | 26% |
|  |  | T1 | 2607 | 35 | 264 | 51% | 2593 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2395 | 29 | 422 | 47% | 2433 | 27% |
|  |  | T1 | 2493 | 35 | 264 | 48% | 2515 | 31% |
|  |  | P1 | 2417 | 34 | 294 | 49% | 2431 | 35% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2074 | 27 | 498 | 48% | 2124 | 26% |
|  |  | T1 | 2203 | 34 | 308 | 46% | 2237 | 24% |
|  |  | P1 | 2118 | 36 | 280 | 50% | 2136 | 23% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.4.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2207 | 47 | 168 | 44% | 2252 | 22% |
|  |  | T1 | 2341 | 34 | 296 | 51% | 2333 | 25% |
|  |  | P1 | 2259 | 53 | 132 | 42% | 2323 | 27% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2138 | 50 | 150 | 50% | 2098 | 21% |
|  |  | T1 | 2255 | 35 | 280 | 50% | 2253 | 23% |
|  |  | P1 | 2188 | 53 | 156 | 55% | 2107 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1963 | 37 | 256 | 50% | 1962 | 21% |
|  |  | P1 | 1908 | 50 | 158 | 50% | 1943 | 20% |
|  |  | E1 | 1875 | 42 | 220 | 55% | 1827 | 20% |