# Engine: Barbarossa

Author: Nicu Ionita

Home: https://github.com/nionita/Barbarossa

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.9.0 | 2026-11-23 | 2059<sub>(-27) | 2526<sub>(+130) | 2650<sub>(+116) |  |
| 0.8.0 | 2026-10-18 | 2086 | 2396 | 2534 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.9.0 | 2026-11-23 | 2141<sub>(+40) | 2511<sub>(+108) | 2549<sub>(+73) |  |
| 0.8.0 | 2026-10-18 | 2101 | 2403 | 2476 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.8.0 | 2026-10-18 | 2101 | 2403 | 2476 |  |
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

Generated: 2026-12-03 05:36:35

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.8.0", "0.9.0"]
  y-axis "Elo Rating" 2000 --> 2700
  line "E1: STC (8.0+0.08s)" [2086, 2059]
  line "E1: LTC (60.0+0.60s)" [2396, 2526]
  line "E1: VLTC (2m24s+1.12s)" [2534, 2650]
  line "P1: STC (8.0+0.08s)" [2101, 2141]
  line "P1: LTC (60.0+0.60s)" [2403, 2511]
  line "P1: VLTC (2m24s+1.12s)" [2476, 2549]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2549 | 97 | 32 | 48% | 2565 | 34% |
|  |  | E1 | 2650 | 57 | 98 | 52% | 2638 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2511 | 66 | 78 | 56% | 2450 | 24% |
|  |  | E1 | 2526 | 57 | 104 | 54% | 2489 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2059 | 56 | 108 | 45% | 2102 | 26% |
|  |  | P1 | 2141 | 69 | 76 | 46% | 2180 | 16% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2476 | 52 | 144 | 61% | 2180 | 27% |
|  |  | E1 | 2534 | 38 | 308 | 65% | 2228 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2403 | 48 | 180 | 61% | 2133 | 21% |
|  |  | E1 | 2396 | 45 | 252 | 70% | 1871 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2101 | 51 | 166 | 63% | 1823 | 23% |
|  |  | E1 | 2086 | 37 | 298 | 52% | 2010 | 22% |