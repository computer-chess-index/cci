# Engine: USunfish

Author: Angel Monreal

Home: https://github.com/fizban99/micropython-usunfish

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-09-12 | 1058<sub>(-23) | 1445<sub>(+17) | 1523<sub>(+49) |  |
| 1.1 | 2026-05-15 | 1081 | 1428 | 1474 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-09-12 | 1064<sub>(+7) | 1409<sub>(-44) | 1547<sub>(+109) |  |
| 1.1 | 2026-05-15 | 1057 | 1453 | 1438 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-09-12 | 1088<sub>(+120) | 1470<sub>(+105) | 1540<sub>(+33) |  |
| 1.1 | 2026-05-15 | 968 | 1365 | 1507 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+USunfish+<version>&body=###%20Engine%20name%0AUSunfish%0A%0A###%20Version%0A1.4" target="_blank">Submit new version</a>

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

Generated: 2026-12-04 05:44:54

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.1", "1.4"]
  y-axis "Elo Rating" 1000 --> 1600
  line "E1: STC (8.0+0.08s)" [1081, 1058]
  line "E1: LTC (60.0+0.60s)" [1428, 1445]
  line "E1: VLTC (2m24s+1.12s)" [1474, 1523]
  line "P1: STC (8.0+0.08s)" [1057, 1064]
  line "P1: LTC (60.0+0.60s)" [1453, 1409]
  line "P1: VLTC (2m24s+1.12s)" [1438, 1547]
```



## Ratings Verlauf T1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.1", "1.4"]
  y-axis "Elo Rating" 900 --> 1600
  line "T1: STC (8.0+0.08s)" [968, 1088]
  line "T1: LTC (60.0+0.60s)" [1365, 1470]
  line "T1: VLTC (2m24s+1.12s)" [1507, 1540]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.4 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1540 | 39 | 238 | 54% | 1507 | 21% |
|  |  | P1 | 1547 | 34 | 324 | 52% | 1534 | 16% |
|  |  | E1 | 1523 | 32 | 356 | 50% | 1530 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1470 | 40 | 220 | 52% | 1449 | 20% |
|  |  | P1 | 1409 | 40 | 230 | 49% | 1426 | 23% |
|  |  | E1 | 1445 | 31 | 370 | 51% | 1430 | 20% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1064 | 36 | 264 | 49% | 1079 | 22% |
|  |  | E1 | 1058 | 30 | 384 | 49% | 1069 | 27% |
|  |  | T1 | 1088 | 36 | 282 | 49% | 1100 | 19% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1507 | 32 | 360 | 51% | 1492 | 19% |
|  |  | P1 | 1438 | 53 | 142 | 46% | 1534 | 21% |
|  |  | E1 | 1474 | 51 | 160 | 42% | 1620 | 20% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1365 | 33 | 344 | 51% | 1354 | 18% |
|  |  | P1 | 1453 | 48 | 170 | 49% | 1497 | 22% |
|  |  | E1 | 1428 | 46 | 186 | 51% | 1454 | 21% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1057 | 52 | 156 | 40% | 1285 | 18% |
|  |  | E1 | 1081 | 47 | 190 | 40% | 1277 | 18% |
|  |  | T1 | 968 | 31 | 404 | 54% | 915 | 21% |