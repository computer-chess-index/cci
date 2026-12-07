# Engine: Liora

Author: Louis Simonet

Home: https://github.com/LFM57/liora-chess-engine

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.13 | 2026-11-19 | 2036<sub>(-30) | 2388<sub>(+39) | 2493<sub>(+81) |  |
| 11.0 | 2026-10-29 | 2066 | 2349 | 2412 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.13 | 2026-11-19 | 2194<sub>(+72) | 2417<sub>(+84) | 2500<sub>(+27) |  |
| 11.0 | 2026-10-29 | 2122 | 2333 | 2473 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 11.0 | 2026-10-29 | 2122 | 2333 | 2473 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Liora+<version>&body=###%20Engine%20name%0ALiora%0A%0A###%20Version%0A11.13" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 06:41:51

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["11.0", "11.13"]
  y-axis "Elo Rating" 2000 --> 2500
  line "E1: STC (8.0+0.08s)" [2066, 2036]
  line "E1: LTC (60.0+0.60s)" [2349, 2388]
  line "E1: VLTC (2m24s+1.12s)" [2412, 2493]
  line "P1: STC (8.0+0.08s)" [2122, 2194]
  line "P1: LTC (60.0+0.60s)" [2333, 2417]
  line "P1: VLTC (2m24s+1.12s)" [2473, 2500]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 11.13 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2500 | 51 | 128 | 51% | 2483 | 30% |
|  |  | E1 | 2493 | 38 | 248 | 52% | 2469 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2417 | 57 | 106 | 55% | 2361 | 27% |
|  |  | E1 | 2388 | 40 | 228 | 52% | 2369 | 21% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2194 | 50 | 140 | 52% | 2172 | 19% |
|  |  | E1 | 2036 | 44 | 182 | 51% | 2029 | 21% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 11.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2412 | 35 | 292 | 48% | 2430 | 16% |
|  |  | P1 | 2473 | 50 | 142 | 55% | 2421 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2349 | 34 | 328 | 46% | 2390 | 15% |
|  |  | P1 | 2333 | 53 | 134 | 49% | 2338 | 12% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2122 | 51 | 140 | 50% | 2126 | 15% |
|  |  | E1 | 2066 | 31 | 402 | 54% | 2018 | 14% |