# Engine: Barbarossa

Author: Nicu Ionita

Home: https://github.com/nionita/Barbarossa

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.9.0 | 2026-11-23 | 2010<sub>(-29) | 2481<sub>(+131) | 2623<sub>(+136) |  |
| 0.8.0 | 2026-10-18 | 2039 | 2350 | 2487 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.9.0 | 2026-11-23 | 2138<sub>(+44) | 2504<sub>(+109) | 2543<sub>(+70) |  |
| 0.8.0 | 2026-10-18 | 2094 | 2395 | 2473 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.8.0 | 2026-10-18 | 2094 | 2395 | 2473 |  |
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

Generated: 2026-12-06 08:18:27

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.8.0", "0.9.0"]
  y-axis "Elo Rating" 2000 --> 2700
  line "E1: STC (8.0+0.08s)" [2039, 2010]
  line "E1: LTC (60.0+0.60s)" [2350, 2481]
  line "E1: VLTC (2m24s+1.12s)" [2487, 2623]
  line "P1: STC (8.0+0.08s)" [2094, 2138]
  line "P1: LTC (60.0+0.60s)" [2395, 2504]
  line "P1: VLTC (2m24s+1.12s)" [2473, 2543]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2543 | 89 | 40 | 49% | 2556 | 28% |
|  |  | E1 | 2623 | 53 | 114 | 54% | 2592 | 32% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2504 | 65 | 82 | 55% | 2453 | 24% |
|  |  | E1 | 2481 | 57 | 104 | 54% | 2445 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2138 | 69 | 76 | 46% | 2176 | 16% |
|  |  | E1 | 2010 | 56 | 108 | 45% | 2052 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2473 | 52 | 144 | 61% | 2178 | 27% |
|  |  | E1 | 2487 | 38 | 308 | 65% | 2184 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2395 | 47 | 184 | 60% | 2137 | 20% |
|  |  | E1 | 2350 | 45 | 252 | 70% | 1833 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2094 | 50 | 170 | 62% | 1828 | 24% |
|  |  | E1 | 2039 | 37 | 298 | 52% | 1966 | 22% |