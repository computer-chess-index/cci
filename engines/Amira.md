# Engine: Amira

Author: Fauzi Dabat Akram

Home: https://github.com/FauziAkram/amira

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.82 | 2026-01-02 | 2184<sub>(+105) | 2454<sub>(+60) | 2588<sub>(+105) |  |
| 1.71 | 2025-10-30 | 2079 | 2394 | 2483 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.82 | 2026-01-02 | 2205<sub>(+85) | 2520<sub>(+164) | 2631<sub>(+167) |  |
| 1.71 | 2025-10-30 | 2120 | 2356 | 2464 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.82 | 2026-01-02 | 2309<sub>(+115) | 2549<sub>(+115) | 2634<sub>(+158) |  |
| 1.71 | 2025-10-30 | 2194 | 2434 | 2476 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Amira+<version>&body=###%20Engine%20name%0AAmira%0A%0A###%20Version%0A1.82" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 05:39:56

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.71", "1.82"]
  y-axis "Elo Rating" 2000 --> 2700
  line "E1: STC (8.0+0.08s)" [2079, 2184]
  line "E1: LTC (60.0+0.60s)" [2394, 2454]
  line "E1: VLTC (2m24s+1.12s)" [2483, 2588]
  line "P1: STC (8.0+0.08s)" [2120, 2205]
  line "P1: LTC (60.0+0.60s)" [2356, 2520]
  line "P1: VLTC (2m24s+1.12s)" [2464, 2631]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.71", "1.82"]
  y-axis "Elo Rating" 2100 --> 2700
  line "T1: STC (8.0+0.08s)" [2194, 2309]
  line "T1: LTC (60.0+0.60s)" [2434, 2549]
  line "T1: VLTC (2m24s+1.12s)" [2476, 2634]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.82 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2634 | 22 | 710 | 48% | 2649 | 29% |
|  |  | P1 | 2631 | 31 | 362 | 50% | 2631 | 27% |
|  |  | E1 | 2588 | 28 | 472 | 54% | 2539 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2549 | 25 | 552 | 51% | 2535 | 24% |
|  |  | P1 | 2520 | 34 | 308 | 52% | 2506 | 28% |
|  |  | E1 | 2454 | 28 | 454 | 50% | 2444 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2309 | 23 | 694 | 51% | 2295 | 23% |
|  |  | P1 | 2205 | 33 | 336 | 51% | 2179 | 22% |
|  |  | E1 | 2184 | 30 | 416 | 50% | 2192 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.71 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2483 | 53 | 134 | 51% | 2460 | 16% |
|  |  | T1 | 2476 | 40 | 220 | 51% | 2466 | 21% |
|  |  | P1 | 2464 | 58 | 112 | 52% | 2417 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2394 | 48 | 168 | 52% | 2365 | 18% |
|  |  | T1 | 2434 | 39 | 248 | 52% | 2425 | 17% |
|  |  | P1 | 2356 | 56 | 124 | 44% | 2438 | 16% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2079 | 46 | 194 | 47% | 2128 | 15% |
|  |  | T1 | 2194 | 43 | 206 | 51% | 2184 | 12% |
|  |  | P1 | 2120 | 52 | 144 | 49% | 2156 | 15% |