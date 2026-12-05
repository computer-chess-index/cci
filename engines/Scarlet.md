# Engine: Scarlet

Author: Evan Guerra

Home: https://github.com/EIG520/scarlet

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-10-13 | 2761<sub>(+741) | 3062<sub>(+677) | 3152<sub>(+641) |  |
| 1.0 | 2026-07-26 | 2020 | 2385 | 2511 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.0 | 2026-10-13 | 2886<sub>(+758) | 3104<sub>(+693) | 3177<sub>(+700) |  |
| 1.0 | 2026-07-26 | 2128 | 2411 | 2477 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-07-26 | 2194 | 2468 | 2520 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Scarlet+<version>&body=###%20Engine%20name%0AScarlet%0A%0A###%20Version%0A1.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-05 05:43:21

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.0", "2.0"]
  y-axis "Elo Rating" 2000 --> 3200
  line "E1: STC (8.0+0.08s)" [2020, 2761]
  line "E1: LTC (60.0+0.60s)" [2385, 3062]
  line "E1: VLTC (2m24s+1.12s)" [2511, 3152]
  line "P1: STC (8.0+0.08s)" [2128, 2886]
  line "P1: LTC (60.0+0.60s)" [2411, 3104]
  line "P1: VLTC (2m24s+1.12s)" [2477, 3177]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3177 | 31 | 304 | 52% | 3150 | 47% |
|  |  | E1 | 3152 | 25 | 444 | 52% | 3132 | 51% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3104 | 33 | 282 | 51% | 3085 | 40% |
|  |  | E1 | 3062 | 25 | 480 | 49% | 3059 | 45% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2886 | 28 | 414 | 48% | 2890 | 36% |
|  |  | E1 | 2761 | 26 | 518 | 54% | 2714 | 30% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2511 | 34 | 312 | 50% | 2506 | 27% |
|  |  | T1 | 2520 | 37 | 252 | 50% | 2525 | 24% |
|  |  | P1 | 2477 | 41 | 226 | 47% | 2491 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2385 | 35 | 286 | 52% | 2352 | 26% |
|  |  | T1 | 2468 | 37 | 250 | 51% | 2437 | 25% |
|  |  | P1 | 2411 | 41 | 220 | 46% | 2457 | 21% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2020 | 32 | 352 | 46% | 2063 | 22% |
|  |  | T1 | 2194 | 39 | 244 | 50% | 2187 | 18% |
|  |  | P1 | 2128 | 38 | 256 | 49% | 2128 | 21% |