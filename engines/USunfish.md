# Engine: USunfish

Author: Angel Monreal

Home: https://github.com/fizban99/micropython-usunfish

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-09-12 | 1058<sub>(-23) | 1443<sub>(+13) | 1517<sub>(+44) |  |
| 1.1 | 2026-05-15 | 1081 | 1430 | 1473 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.4 | 2026-09-12 | 1072<sub>(+18) | 1408<sub>(-23) | 1550<sub>(+111) |  |
| 1.1 | 2026-05-15 | 1054 | 1431 | 1439 |  |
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

Generated: 2026-12-01 05:44:45

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["1.1", "1.4"]
  y-axis "Elo Rating" 1000 --> 1600
  line "E1: STC (8.0+0.08s)" [1081, 1058]
  line "E1: LTC (60.0+0.60s)" [1430, 1443]
  line "E1: VLTC (2m24s+1.12s)" [1473, 1517]
  line "P1: STC (8.0+0.08s)" [1054, 1072]
  line "P1: LTC (60.0+0.60s)" [1431, 1408]
  line "P1: VLTC (2m24s+1.12s)" [1439, 1550]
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
| 1.4 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1550 | 34 | 324 | 52% | 1536 | 16% |
|  |  | E1 | 1517 | 32 | 352 | 50% | 1530 | 21% |
|  |  | T1 | 1540 | 39 | 238 | 54% | 1507 | 21% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1408 | 41 | 226 | 49% | 1427 | 23% |
|  |  | E1 | 1443 | 32 | 366 | 51% | 1431 | 20% |
|  |  | T1 | 1470 | 40 | 220 | 52% | 1449 | 20% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1072 | 37 | 252 | 49% | 1085 | 23% |
|  |  | E1 | 1058 | 30 | 384 | 49% | 1069 | 27% |
|  |  | T1 | 1088 | 36 | 282 | 49% | 1100 | 19% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1439 | 54 | 138 | 46% | 1536 | 22% |
|  |  | E1 | 1473 | 51 | 160 | 42% | 1619 | 20% |
|  |  | T1 | 1507 | 32 | 360 | 51% | 1492 | 19% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1431 | 50 | 154 | 46% | 1504 | 22% |
|  |  | E1 | 1430 | 46 | 186 | 51% | 1455 | 21% |
|  |  | T1 | 1365 | 33 | 344 | 51% | 1354 | 18% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1054 | 54 | 144 | 38% | 1310 | 17% |
|  |  | E1 | 1081 | 47 | 190 | 40% | 1277 | 18% |
|  |  | T1 | 968 | 31 | 404 | 54% | 915 | 21% |