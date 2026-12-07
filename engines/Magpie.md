# Engine: Magpie

Author: George Bland

Home: https://github.com/mrgwbland/Magpie

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.3 | 2026-08-12 | 687<sub>(+113) | 672<sub>(+185) | 674<sub>(+127) |  |
| 0.2 | 2026-08-07 | 574 | 487 | 547 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.3 | 2026-08-12 | 583<sub>(+169) | 620<sub>(+93) | 556<sub>(+69) |  |
| 0.2 | 2026-08-07 | 414 | 527 | 487 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.3 | 2026-08-12 | 589<sub>(+166) | 586<sub>(+146) | 581<sub>(+131) |  |
| 0.2 | 2026-08-07 | 423 | 440 | 450 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Magpie+<version>&body=###%20Engine%20name%0AMagpie%0A%0A###%20Version%0A0.3" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 06:45:02

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.2", "0.3"]
  y-axis "Elo Rating" 400 --> 700
  line "E1: STC (8.0+0.08s)" [574, 687]
  line "E1: LTC (60.0+0.60s)" [487, 672]
  line "E1: VLTC (2m24s+1.12s)" [547, 674]
  line "P1: STC (8.0+0.08s)" [414, 583]
  line "P1: LTC (60.0+0.60s)" [527, 620]
  line "P1: VLTC (2m24s+1.12s)" [487, 556]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.2", "0.3"]
  y-axis "Elo Rating" 400 --> 600
  line "T1: STC (8.0+0.08s)" [423, 589]
  line "T1: LTC (60.0+0.60s)" [440, 586]
  line "T1: VLTC (2m24s+1.12s)" [450, 581]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.3 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 581 | 43 | 208 | 50% | 587 | 22% |
|  |  | P1 | 556 | 55 | 160 | 38% | 1057 | 23% |
|  |  | E1 | 674 | 42 | 246 | 48% | 814 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 586 | 44 | 204 | 50% | 576 | 25% |
|  |  | P1 | 620 | 55 | 132 | 50% | 768 | 27% |
|  |  | E1 | 672 | 41 | 236 | 47% | 756 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 589 | 44 | 220 | 47% | 648 | 16% |
|  |  | P1 | 583 | 55 | 136 | 45% | 845 | 20% |
|  |  | E1 | 687 | 40 | 256 | 47% | 753 | 18% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 547 | 84 | 76 | 19% | 1272 | 28% |
|  |  | T1 | 450 | 45 | 208 | 35% | 687 | 35% |
|  |  | P1 | 487 | 114 | 60 | 13% | 1520 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 487 | 82 | 68 | 29% | 992 | 29% |
|  |  | T1 | 440 | 46 | 192 | 36% | 645 | 38% |
|  |  | P1 | 527 | 106 | 56 | 18% | 1233 | 18% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 423 | 46 | 188 | 37% | 598 | 35% |
|  |  | P1 | 414 | 100 | 52 | 22% | 1076 | 25% |
|  |  | E1 | 574 | 85 | 70 | 19% | 1239 | 31% |