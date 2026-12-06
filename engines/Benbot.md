# Engine: Benbot

Author: Ben Vining

Home: https://github.com/benthevining/BenBot

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.7.5 | 2026-03-06 | 1156 | 1310 | 1374 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.7.5 | 2026-03-06 | 1166 | 1310 | 1382 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 1.7.5 | 2026-03-06 | 1165 | 1319 | 1443 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Benbot+<version>&body=###%20Engine%20name%0ABenbot%0A%0A###%20Version%0A1.7.5" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 08:19:51



## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 1.7.5 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1443 | 27 | 514 | 50% | 1442 | 31% |
|  |  | P1 | 1382 | 43 | 186 | 53% | 1346 | 27% |
|  |  | E1 | 1374 | 31 | 352 | 51% | 1389 | 35% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 1319 | 27 | 534 | 54% | 1251 | 27% |
|  |  | P1 | 1310 | 38 | 244 | 53% | 1303 | 27% |
|  |  | E1 | 1310 | 31 | 364 | 49% | 1341 | 28% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 1165 | 26 | 632 | 51% | 1157 | 21% |
|  |  | P1 | 1166 | 36 | 274 | 52% | 1142 | 27% |
|  |  | E1 | 1156 | 29 | 434 | 50% | 1165 | 25% |