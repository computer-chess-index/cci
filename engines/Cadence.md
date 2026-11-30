# Engine: Cadence

Author: Michael Grounds

Home: https://github.com/grounzero/cadence

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-25 | 2969<sub>(+727) | 3201<sub>(+554) | 3359<sub>(+685) |  |
| 0.6.0 | 2026-11-14 | 2242 | 2647 | 2674 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-25 | 2954<sub>(+728) | 3202<sub>(+542) | 3313<sub>(+641) |  |
| 0.6.0 | 2026-11-14 | 2226 | 2660 | 2672 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-14 | 2226 | 2660 | 2672 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Cadence+<version>&body=###%20Engine%20name%0ACadence%0A%0A###%20Version%0A0.7.0" target="_blank">Submit new version</a>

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

Generated: 2026-11-30 05:36:45

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.6.0", "0.7.0"]
  y-axis "Elo Rating" 2200 --> 3400
  line "E1: STC (8.0+0.08s)" [2242, 2969]
  line "E1: LTC (60.0+0.60s)" [2647, 3201]
  line "E1: VLTC (2m24s+1.12s)" [2674, 3359]
  line "P1: STC (8.0+0.08s)" [2226, 2954]
  line "P1: LTC (60.0+0.60s)" [2660, 3202]
  line "P1: VLTC (2m24s+1.12s)" [2672, 3313]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3313 | 50 | 108 | 53% | 3270 | 61% |
|  |  | E1 | 3359 | 36 | 206 | 53% | 3317 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3201 | 35 | 240 | 57% | 3131 | 55% |
|  |  | P1 | 3202 | 38 | 196 | 58% | 3124 | 54% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2969 | 33 | 280 | 57% | 2890 | 46% |
|  |  | P1 | 2954 | 46 | 144 | 58% | 2847 | 51% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2672 | 43 | 188 | 57% | 2600 | 26% |
|  |  | E1 | 2674 | 46 | 160 | 52% | 2658 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2660 | 42 | 192 | 54% | 2614 | 28% |
|  |  | E1 | 2647 | 39 | 224 | 50% | 2646 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2226 | 45 | 180 | 46% | 2276 | 21% |
|  |  | E1 | 2242 | 41 | 206 | 50% | 2248 | 27% |