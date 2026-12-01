# Engine: Cadence

Author: Michael Grounds

Home: https://github.com/grounzero/cadence

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-25 | 2973<sub>(+731) | 3198<sub>(+551) | 3352<sub>(+679) |  |
| 0.6.0 | 2026-11-14 | 2242 | 2647 | 2673 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-25 | 2954<sub>(+729) | 3202<sub>(+553) | 3310<sub>(+640) |  |
| 0.6.0 | 2026-11-14 | 2225 | 2649 | 2670 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-14 | 2225 | 2649 | 2670 |  |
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

Generated: 2026-12-01 05:36:47

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.6.0", "0.7.0"]
  y-axis "Elo Rating" 2200 --> 3400
  line "E1: STC (8.0+0.08s)" [2242, 2973]
  line "E1: LTC (60.0+0.60s)" [2647, 3198]
  line "E1: VLTC (2m24s+1.12s)" [2673, 3352]
  line "P1: STC (8.0+0.08s)" [2225, 2954]
  line "P1: LTC (60.0+0.60s)" [2649, 3202]
  line "P1: VLTC (2m24s+1.12s)" [2670, 3310]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3352 | 34 | 228 | 52% | 3322 | 68% |
|  |  | P1 | 3310 | 50 | 108 | 53% | 3267 | 61% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3198 | 34 | 244 | 57% | 3132 | 55% |
|  |  | P1 | 3202 | 36 | 216 | 57% | 3129 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2973 | 33 | 284 | 57% | 2892 | 46% |
|  |  | P1 | 2954 | 41 | 176 | 57% | 2863 | 49% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2670 | 43 | 188 | 57% | 2599 | 26% |
|  |  | E1 | 2673 | 46 | 160 | 52% | 2658 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2649 | 42 | 196 | 53% | 2612 | 28% |
|  |  | E1 | 2647 | 39 | 224 | 50% | 2646 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2225 | 45 | 180 | 46% | 2275 | 21% |
|  |  | E1 | 2242 | 41 | 206 | 50% | 2248 | 27% |