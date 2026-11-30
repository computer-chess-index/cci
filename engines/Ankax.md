# Engine: Ankax

Author: Amrou Anka

Home: https://github.com/amrouanka/ankax-chess

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-17 | 2169<sub>(+60) | 2460<sub>(-5) | 2533<sub>(-6) |  |
| 1.0.6 | 2026-11-12 | 2109<sub>(-13) | 2465<sub>(+120) | 2539<sub>(+79) |  |
| 1.0.4 | 2026-11-10 | 2122 | 2345 | 2460 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.1.0 | 2026-11-17 | 2191<sub>(+89) | 2423<sub>(-26) | 2516<sub>(-18) |  |
| 1.0.6 | 2026-11-12 | 2102<sub>(+45) | 2449<sub>(+69) | 2534<sub>(+189) |  |
| 1.0.4 | 2026-11-10 | 2057 | 2380 | 2345 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0.4 | 2026-11-10 | 2057 | 2380 | 2345 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Ankax+<version>&body=###%20Engine%20name%0AAnkax%0A%0A###%20Version%0A1.1.0" target="_blank">Submit new version</a>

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

Generated: 2026-11-30 05:35:40

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0.4", "1.0.6", "1.1.0"]
  y-axis "Elo Rating" 2000 --> 2600
  line "E1: STC (8.0+0.08s)" [2122, 2109, 2169]
  line "E1: LTC (60.0+0.60s)" [2345, 2465, 2460]
  line "E1: VLTC (2m24s+1.12s)" [2460, 2539, 2533]
  line "P1: STC (8.0+0.08s)" [2057, 2102, 2191]
  line "P1: LTC (60.0+0.60s)" [2380, 2449, 2423]
  line "P1: VLTC (2m24s+1.12s)" [2345, 2534, 2516]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2516 | 47 | 140 | 51% | 2506 | 35% |
|  |  | E1 | 2533 | 40 | 208 | 48% | 2549 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2423 | 50 | 132 | 48% | 2448 | 29% |
|  |  | E1 | 2460 | 38 | 228 | 52% | 2449 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2191 | 46 | 164 | 50% | 2199 | 24% |
|  |  | E1 | 2169 | 40 | 236 | 51% | 2201 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.6 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2534 | 52 | 124 | 43% | 2601 | 31% |
|  |  | E1 | 2539 | 48 | 140 | 53% | 2519 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2449 | 46 | 156 | 48% | 2466 | 28% |
|  |  | E1 | 2465 | 46 | 164 | 52% | 2444 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2102 | 44 | 178 | 46% | 2141 | 22% |
|  |  | E1 | 2109 | 40 | 220 | 47% | 2144 | 25% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2345 | 43 | 186 | 49% | 2352 | 24% |
|  |  | E1 | 2460 | 41 | 204 | 52% | 2445 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2380 | 49 | 150 | 58% | 2310 | 28% |
|  |  | E1 | 2345 | 41 | 204 | 50% | 2333 | 29% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2057 | 47 | 172 | 51% | 2010 | 18% |
|  |  | E1 | 2122 | 42 | 208 | 56% | 2044 | 22% |