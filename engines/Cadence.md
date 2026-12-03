# Engine: Cadence

Author: Michael Grounds

Home: https://github.com/grounzero/cadence

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-25 | 2970<sub>(+729) | 3195<sub>(+552) | 3333<sub>(+637) |  |
| 0.6.0 | 2026-11-14 | 2241 | 2643 | 2696 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-25 | 2950<sub>(+725) | 3202<sub>(+544) | 3308<sub>(+638) |  |
| 0.6.0 | 2026-11-14 | 2225 | 2658 | 2670 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-14 | 2225 | 2658 | 2670 |  |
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

Generated: 2026-12-03 05:37:02

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.6.0", "0.7.0"]
  y-axis "Elo Rating" 2200 --> 3400
  line "E1: STC (8.0+0.08s)" [2241, 2970]
  line "E1: LTC (60.0+0.60s)" [2643, 3195]
  line "E1: VLTC (2m24s+1.12s)" [2696, 3333]
  line "P1: STC (8.0+0.08s)" [2225, 2950]
  line "P1: LTC (60.0+0.60s)" [2658, 3202]
  line "P1: VLTC (2m24s+1.12s)" [2670, 3308]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3308 | 49 | 112 | 53% | 3267 | 63% |
|  |  | E1 | 3333 | 29 | 322 | 50% | 3321 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3195 | 32 | 276 | 56% | 3136 | 55% |
|  |  | P1 | 3202 | 35 | 228 | 57% | 3132 | 57% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2970 | 32 | 292 | 57% | 2890 | 46% |
|  |  | P1 | 2950 | 40 | 184 | 57% | 2866 | 50% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2670 | 43 | 188 | 57% | 2599 | 26% |
|  |  | E1 | 2696 | 42 | 192 | 54% | 2658 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2658 | 41 | 200 | 54% | 2612 | 27% |
|  |  | E1 | 2643 | 39 | 224 | 50% | 2641 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2225 | 44 | 184 | 46% | 2275 | 21% |
|  |  | E1 | 2241 | 41 | 206 | 50% | 2246 | 27% |