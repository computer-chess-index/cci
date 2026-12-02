# Engine: Barbarossa

Author: Nicu Ionita

Home: https://github.com/nionita/Barbarossa

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.9.0 | 2026-11-23 | 2059<sub>(-28) | 2529<sub>(+131) | 2661<sub>(+126) |  |
| 0.8.0 | 2026-10-18 | 2087 | 2398 | 2535 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.9.0 | 2026-11-23 | 2138<sub>(+41) | 2512<sub>(+112) | 2546<sub>(+73) |  |
| 0.8.0 | 2026-10-18 | 2097 | 2400 | 2473 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.8.0 | 2026-10-18 | 2097 | 2400 | 2473 |  |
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

Generated: 2026-12-02 05:36:22

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.8.0", "0.9.0"]
  y-axis "Elo Rating" 2000 --> 2700
  line "E1: STC (8.0+0.08s)" [2087, 2059]
  line "E1: LTC (60.0+0.60s)" [2398, 2529]
  line "E1: VLTC (2m24s+1.12s)" [2535, 2661]
  line "P1: STC (8.0+0.08s)" [2097, 2138]
  line "P1: LTC (60.0+0.60s)" [2400, 2512]
  line "P1: VLTC (2m24s+1.12s)" [2473, 2546]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.9.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2661 | 59 | 94 | 53% | 2639 | 31% |
|  |  | P1 | 2546 | 97 | 32 | 48% | 2562 | 34% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2529 | 57 | 104 | 54% | 2492 | 25% |
|  |  | P1 | 2512 | 70 | 70 | 56% | 2442 | 24% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2059 | 56 | 108 | 45% | 2102 | 26% |
|  |  | P1 | 2138 | 69 | 76 | 46% | 2178 | 16% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.8.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2473 | 52 | 144 | 61% | 2178 | 27% |
|  |  | E1 | 2535 | 38 | 308 | 65% | 2230 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2400 | 48 | 180 | 61% | 2130 | 21% |
|  |  | E1 | 2398 | 45 | 252 | 70% | 1872 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2097 | 51 | 166 | 63% | 1818 | 23% |
|  |  | E1 | 2087 | 37 | 298 | 52% | 2012 | 22% |