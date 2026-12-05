# Engine: Fatpanda

Author: Rahul Biradar

Home: https://github.com/Rahulbiradar9/FatPanda

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.1.0 | 2026-09-26 | 1235 | 1489 | 1513 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.1.0 | 2026-09-26 | 1245 | 1480 | 1536 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.1.0 | 2026-09-26 | 1256 | 1528 | 1594 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Fatpanda+<version>&body=###%20Engine%20name%0AFatpanda%0A%0A###%20Version%0A0.1.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-05 08:15:44



## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 1536 | 39 | 226 | 50% | 1542 | 29% |
|  |  | E1 | 1513 | 32 | 318 | 50% | 1509 | 30% |
|  |  | T1 | 1594 | 44 | 180 | 43% | 1685 | 29% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 1480 | 37 | 240 | 54% | 1439 | 30% |
|  |  | E1 | 1489 | 31 | 356 | 54% | 1445 | 31% |
|  |  | T1 | 1528 | 44 | 192 | 43% | 1617 | 25% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1245 | 37 | 270 | 53% | 1216 | 27% |
|  |  | E1 | 1235 | 30 | 384 | 54% | 1185 | 30% |
|  |  | T1 | 1256 | 42 | 198 | 46% | 1296 | 26% |