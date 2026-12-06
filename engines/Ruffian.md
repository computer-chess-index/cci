# Engine: Ruffian

Author: 

Home: 

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.1.0 | 2026-05-20 | 1478 | 1805 | 1891 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 5.1.0 | 2026-05-20 | 1478 | 1805 | 1891 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.1.0 | 2004-02-01 | 2161<sub>(+12) | 2457<sub>(+12) | 2508<sub>(+20) |  |
| 1.0.5 | 2003-03-19 | 2149 | 2445 | 2488 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Ruffian+<version>&body=###%20Engine%20name%0ARuffian%0A%0A###%20Version%0A2.1.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 09:49:19

## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.5", "2.1.0"]
  y-axis "Elo Rating" 2100 --> 2600
  line "T1: STC (8.0+0.08s)" [2149, 2161]
  line "T1: LTC (60.0+0.60s)" [2445, 2457]
  line "T1: VLTC (2m24s+1.12s)" [2488, 2508]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2508 | 51 | 132 | 50% | 2508 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2373 | 32 | 364 | 48% | 2392 | 21% |
|  |  | P1 | 2446 | 35 | 296 | 49% | 2469 | 24% |
|  |  | T1 | 2457 | 28 | 434 | 49% | 2469 | 22% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2070 | 30 | 420 | 49% | 2115 | 20% |
|  |  | P1 | 2133 | 35 | 280 | 52% | 2121 | 25% |
|  |  | T1 | 2161 | 23 | 658 | 50% | 2159 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.5 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2488 | 38 | 260 | 48% | 2512 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2361 | 44 | 176 | 45% | 2430 | 30% |
|  |  | P1 | 2350 | 56 | 112 | 47% | 2398 | 28% |
|  |  | T1 | 2445 | 15 | 1464 | 50% | 2446 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2080 | 43 | 200 | 49% | 2117 | 22% |
|  |  | P1 | 2093 | 50 | 148 | 48% | 2128 | 22% |
|  |  | T1 | 2149 | 16 | 1560 | 47% | 2210 | 20% |