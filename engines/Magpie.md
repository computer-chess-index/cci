# Engine: Magpie

Author: George Bland

Home: https://github.com/mrgwbland/Magpie

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.3 | 2026-08-12 | 686<sub>(+114) | 671<sub>(+211) | 672<sub>(+129) |  |
| 0.2 | 2026-08-07 | 572 | 460 | 543 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.3 | 2026-08-12 | 571<sub>(+157) | 618<sub>(+94) | 556<sub>(+70) |  |
| 0.2 | 2026-08-07 | 414 | 524 | 486 |  |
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

Generated: 2026-12-06 09:19:09

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["0.2", "0.3"]
  y-axis "Elo Rating" 400 --> 700
  line "E1: STC (8.0+0.08s)" [572, 686]
  line "E1: LTC (60.0+0.60s)" [460, 671]
  line "E1: VLTC (2m24s+1.12s)" [543, 672]
  line "P1: STC (8.0+0.08s)" [414, 571]
  line "P1: LTC (60.0+0.60s)" [524, 618]
  line "P1: VLTC (2m24s+1.12s)" [486, 556]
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
| 0.3 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 556 | 55 | 160 | 38% | 1054 | 23% |
|  |  | E1 | 672 | 42 | 246 | 48% | 813 | 21% |
|  |  | T1 | 581 | 43 | 208 | 50% | 587 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 618 | 55 | 132 | 50% | 767 | 27% |
|  |  | E1 | 671 | 41 | 236 | 47% | 755 | 25% |
|  |  | T1 | 586 | 44 | 204 | 50% | 576 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 686 | 40 | 256 | 47% | 752 | 18% |
|  |  | T1 | 589 | 44 | 220 | 47% | 648 | 16% |
|  |  | P1 | 571 | 56 | 132 | 44% | 857 | 20% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.2 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 450 | 45 | 208 | 35% | 687 | 35% |
|  |  | P1 | 486 | 113 | 60 | 13% | 1515 | 18% |
|  |  | E1 | 543 | 84 | 76 | 19% | 1268 | 28% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 440 | 46 | 192 | 36% | 645 | 38% |
|  |  | P1 | 524 | 106 | 56 | 18% | 1227 | 18% |
|  |  | E1 | 460 | 85 | 64 | 26% | 1026 | 30% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 423 | 46 | 188 | 37% | 598 | 35% |
|  |  | P1 | 414 | 100 | 52 | 22% | 1073 | 25% |
|  |  | E1 | 572 | 85 | 70 | 19% | 1238 | 31% |