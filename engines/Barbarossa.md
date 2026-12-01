# Engine: Barbarossa

Author: Nicu Ionita

Home: https://github.com/nionita/Barbarossa

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.9.0 | 2026-11-23 | 2067<sub>(-20) | 2542<sub>(+143) | 2661<sub>(+127) |  |
| 0.8.0 | 2026-10-18 | 2087 | 2399 | 2534 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.9.0 | 2026-11-23 | 2142<sub>(+43) | 2514<sub>(+112) | 2552<sub>(+76) |  |
| 0.8.0 | 2026-10-18 | 2099 | 2402 | 2476 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.8.0 | 2026-10-18 | 2099 | 2402 | 2476 |  |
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

Generated: 2026-12-01 05:36:23

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.8.0", "0.9.0"]
  y-axis "Elo Rating" 2000 --> 2700
  line "E1: STC (8.0+0.08s)" [2087, 2067]
  line "E1: LTC (60.0+0.60s)" [2399, 2542]
  line "E1: VLTC (2m24s+1.12s)" [2534, 2661]
  line "P1: STC (8.0+0.08s)" [2099, 2142]
  line "P1: LTC (60.0+0.60s)" [2402, 2514]
  line "P1: VLTC (2m24s+1.12s)" [2476, 2552]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2552 | 97 | 32 | 48% | 2568 | 34% |
|  |  | E1 | 2661 | 59 | 94 | 53% | 2639 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2542 | 59 | 96 | 56% | 2487 | 26% |
|  |  | P1 | 2514 | 70 | 70 | 56% | 2445 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2067 | 59 | 96 | 45% | 2110 | 26% |
|  |  | P1 | 2142 | 69 | 76 | 46% | 2180 | 16% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2476 | 52 | 144 | 61% | 2180 | 27% |
|  |  | E1 | 2534 | 38 | 304 | 65% | 2226 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2402 | 48 | 180 | 61% | 2132 | 21% |
|  |  | E1 | 2399 | 45 | 252 | 70% | 1872 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2099 | 51 | 166 | 63% | 1823 | 23% |
|  |  | E1 | 2087 | 37 | 298 | 52% | 2012 | 22% |