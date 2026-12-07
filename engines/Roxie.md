# Engine: Roxie

Author: Sham Sujith

Home: https://github.com/sham-404/roxie

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-30 | 2642<sub>(+734) | 2965<sub>(+671) | 3066<sub>(+662) |  |
| 0.6.3 | 2026-07-22 | 1908 | 2294 | 2404 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-30 | 2762<sub>(+769) | 3020<sub>(+705) | 3144<sub>(+683) |  |
| 0.6.3 | 2026-07-22 | 1993 | 2315 | 2461 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.3 | 2026-07-22 | 2041 | 2367 | 2518 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Roxie+<version>&body=###%20Engine%20name%0ARoxie%0A%0A###%20Version%0A0.6.3" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 07:14:21

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.6.3", "0.7.0"]
  y-axis "Elo Rating" 1900 --> 3200
  line "E1: STC (8.0+0.08s)" [1908, 2642]
  line "E1: LTC (60.0+0.60s)" [2294, 2965]
  line "E1: VLTC (2m24s+1.12s)" [2404, 3066]
  line "P1: STC (8.0+0.08s)" [1993, 2762]
  line "P1: LTC (60.0+0.60s)" [2315, 3020]
  line "P1: VLTC (2m24s+1.12s)" [2461, 3144]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3144 | 42 | 172 | 55% | 3089 | 47% |
|  |  | E1 | 3066 | 31 | 332 | 53% | 3019 | 36% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3020 | 43 | 154 | 55% | 2971 | 50% |
|  |  | E1 | 2965 | 29 | 392 | 53% | 2924 | 36% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2762 | 45 | 172 | 57% | 2677 | 27% |
|  |  | E1 | 2642 | 36 | 288 | 57% | 2549 | 24% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.3 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 2518 | 31 | 352 | 50% | 2516 | 32% |
|  |  | P1 | 2461 | 37 | 248 | 50% | 2444 | 33% |
|  |  | E1 | 2404 | 29 | 416 | 46% | 2439 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 2367 | 31 | 352 | 46% | 2407 | 26% |
|  |  | P1 | 2315 | 38 | 244 | 49% | 2342 | 29% |
|  |  | E1 | 2294 | 29 | 408 | 49% | 2319 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 2041 | 31 | 376 | 46% | 2088 | 24% |
|  |  | P1 | 1993 | 36 | 280 | 52% | 1959 | 25% |
|  |  | E1 | 1908 | 29 | 422 | 50% | 1909 | 22% |