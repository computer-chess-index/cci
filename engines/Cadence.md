# Engine: Cadence

Author: Michael Grounds

Home: https://github.com/grounzero/cadence

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-25 | 2908<sub>(+714) | 3158<sub>(+561) | 3286<sub>(+620) |  |
| 0.6.0 | 2026-11-14 | 2194 | 2597 | 2666 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.0 | 2026-11-25 | 2959<sub>(+723) | 3202<sub>(+545) | 3295<sub>(+619) |  |
| 0.6.0 | 2026-11-14 | 2236 | 2657 | 2676 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.6.0 | 2026-11-14 | 2236 | 2657 | 2676 |  |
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

Generated: 2026-12-07 05:52:49

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.6.0", "0.7.0"]
  y-axis "Elo Rating" 2100 --> 3300
  line "E1: STC (8.0+0.08s)" [2194, 2908]
  line "E1: LTC (60.0+0.60s)" [2597, 3158]
  line "E1: VLTC (2m24s+1.12s)" [2666, 3286]
  line "P1: STC (8.0+0.08s)" [2236, 2959]
  line "P1: LTC (60.0+0.60s)" [2657, 3202]
  line "P1: VLTC (2m24s+1.12s)" [2676, 3295]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3295 | 36 | 208 | 50% | 3286 | 61% |
|  |  | E1 | 3286 | 27 | 346 | 50% | 3276 | 66% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3202 | 34 | 248 | 56% | 3144 | 57% |
|  |  | E1 | 3158 | 29 | 332 | 56% | 3101 | 56% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2959 | 37 | 220 | 56% | 2888 | 48% |
|  |  | E1 | 2908 | 29 | 364 | 54% | 2861 | 47% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2666 | 37 | 240 | 55% | 2622 | 28% |
|  |  | P1 | 2676 | 43 | 188 | 57% | 2603 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2597 | 39 | 224 | 50% | 2596 | 25% |
|  |  | P1 | 2657 | 40 | 212 | 53% | 2620 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 2194 | 40 | 210 | 50% | 2199 | 26% |
|  |  | P1 | 2236 | 43 | 192 | 47% | 2276 | 21% |