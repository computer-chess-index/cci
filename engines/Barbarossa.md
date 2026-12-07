# Engine: Barbarossa

Author: Nicu Ionita

Home: https://github.com/nionita/Barbarossa

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.9.0 | 2026-11-23 | 2010<sub>(-30) | 2481<sub>(+128) | 2614<sub>(+126) |  |
| 0.8.0 | 2026-10-18 | 2040 | 2353 | 2488 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.9.0 | 2026-11-23 | 2144<sub>(+45) | 2512<sub>(+109) | 2552<sub>(+71) |  |
| 0.8.0 | 2026-10-18 | 2099 | 2403 | 2481 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.8.0 | 2026-10-18 | 2099 | 2403 | 2481 |  |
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

Generated: 2026-12-07 05:46:03

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.8.0", "0.9.0"]
  y-axis "Elo Rating" 2000 --> 2700
  line "E1: STC (8.0+0.08s)" [2040, 2010]
  line "E1: LTC (60.0+0.60s)" [2353, 2481]
  line "E1: VLTC (2m24s+1.12s)" [2488, 2614]
  line "P1: STC (8.0+0.08s)" [2099, 2144]
  line "P1: LTC (60.0+0.60s)" [2403, 2512]
  line "P1: VLTC (2m24s+1.12s)" [2481, 2552]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2552 | 85 | 44 | 49% | 2562 | 30% |
|  |  | E1 | 2614 | 52 | 118 | 52% | 2596 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2512 | 65 | 82 | 55% | 2461 | 24% |
|  |  | E1 | 2481 | 56 | 108 | 54% | 2446 | 26% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2144 | 69 | 76 | 46% | 2183 | 16% |
|  |  | E1 | 2010 | 56 | 108 | 45% | 2053 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2488 | 38 | 308 | 65% | 2186 | 18% |
|  |  | P1 | 2481 | 52 | 144 | 61% | 2186 | 27% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2353 | 45 | 252 | 70% | 1835 | 15% |
|  |  | P1 | 2403 | 48 | 184 | 60% | 2144 | 20% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2040 | 37 | 298 | 52% | 1968 | 22% |
|  |  | P1 | 2099 | 50 | 170 | 62% | 1833 | 24% |