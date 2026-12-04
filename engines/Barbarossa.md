# Engine: Barbarossa

Author: Nicu Ionita

Home: https://github.com/nionita/Barbarossa

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.9.0 | 2026-11-23 | 2057<sub>(-30) | 2527<sub>(+129) | 2654<sub>(+120) |  |
| 0.8.0 | 2026-10-18 | 2087 | 2398 | 2534 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.9.0 | 2026-11-23 | 2142<sub>(+48) | 2506<sub>(+102) | 2546<sub>(+69) |  |
| 0.8.0 | 2026-10-18 | 2094 | 2404 | 2477 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.8.0 | 2026-10-18 | 2094 | 2404 | 2477 |  |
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

Generated: 2026-12-04 05:36:22

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.8.0", "0.9.0"]
  y-axis "Elo Rating" 2000 --> 2700
  line "E1: STC (8.0+0.08s)" [2087, 2057]
  line "E1: LTC (60.0+0.60s)" [2398, 2527]
  line "E1: VLTC (2m24s+1.12s)" [2534, 2654]
  line "P1: STC (8.0+0.08s)" [2094, 2142]
  line "P1: LTC (60.0+0.60s)" [2404, 2506]
  line "P1: VLTC (2m24s+1.12s)" [2477, 2546]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2546 | 89 | 40 | 49% | 2558 | 28% |
|  |  | E1 | 2654 | 56 | 102 | 52% | 2638 | 31% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2506 | 65 | 82 | 55% | 2454 | 24% |
|  |  | E1 | 2527 | 57 | 104 | 54% | 2491 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2142 | 69 | 76 | 46% | 2180 | 16% |
|  |  | E1 | 2057 | 56 | 108 | 45% | 2101 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2477 | 52 | 144 | 61% | 2180 | 27% |
|  |  | E1 | 2534 | 38 | 308 | 65% | 2229 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2404 | 48 | 180 | 61% | 2133 | 21% |
|  |  | E1 | 2398 | 45 | 252 | 70% | 1872 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2094 | 50 | 170 | 62% | 1829 | 24% |
|  |  | E1 | 2087 | 37 | 298 | 52% | 2012 | 22% |