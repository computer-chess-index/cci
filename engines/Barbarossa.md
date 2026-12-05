# Engine: Barbarossa

Author: Nicu Ionita

Home: https://github.com/nionita/Barbarossa

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.9.0 | 2026-11-23 | 2012<sub>(-29) | 2483<sub>(+131) | 2624<sub>(+136) |  |
| 0.8.0 | 2026-10-18 | 2041 | 2352 | 2488 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.9.0 | 2026-11-23 | 2145<sub>(+46) | 2510<sub>(+103) | 2550<sub>(+71) |  |
| 0.8.0 | 2026-10-18 | 2099 | 2407 | 2479 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.8.0 | 2026-10-18 | 2099 | 2407 | 2479 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Barbarossa+<version>&body=###%20Engine%20name%0ABarbarossa%0A%0A###%20Version%0A0.9.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-05 05:36:25

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.8.0", "0.9.0"]
  y-axis "Elo Rating" 2000 --> 2700
  line "E1: STC (8.0+0.08s)" [2041, 2012]
  line "E1: LTC (60.0+0.60s)" [2352, 2483]
  line "E1: VLTC (2m24s+1.12s)" [2488, 2624]
  line "P1: STC (8.0+0.08s)" [2099, 2145]
  line "P1: LTC (60.0+0.60s)" [2407, 2510]
  line "P1: VLTC (2m24s+1.12s)" [2479, 2550]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2550 | 89 | 40 | 49% | 2562 | 28% |
|  |  | E1 | 2624 | 53 | 114 | 54% | 2595 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2510 | 65 | 82 | 55% | 2458 | 24% |
|  |  | E1 | 2483 | 57 | 104 | 54% | 2446 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2145 | 69 | 76 | 46% | 2184 | 16% |
|  |  | E1 | 2012 | 56 | 108 | 45% | 2055 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2488 | 38 | 308 | 65% | 2186 | 18% |
|  |  | P1 | 2479 | 52 | 144 | 61% | 2183 | 27% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2352 | 45 | 252 | 70% | 1835 | 15% |
|  |  | P1 | 2407 | 48 | 180 | 61% | 2136 | 21% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2041 | 37 | 298 | 52% | 1968 | 22% |
|  |  | P1 | 2099 | 50 | 170 | 62% | 1833 | 24% |