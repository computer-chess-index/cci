# Engine: Eonego

Author: 

Home: https://github.com/Houijasu/Eonego

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.1.0 | 2026-07-27 | 3025 | 3355 | 3414 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.1.0 | 2026-07-27 | 3131 | 3394 | 3471 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.1.0 | 2026-07-27 | 3119 | 3375 | 3440 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Eonego+<version>&body=###%20Engine%20name%0AEonego%0A%0A###%20Version%0A0.1.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-05 08:15:23



## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3471 | 32 | 246 | 52% | 3453 | 72% |
|  |  | E1 | 3414 | 25 | 404 | 50% | 3417 | 71% |
|  |  | T1 | 3440 | 27 | 342 | 52% | 3402 | 70% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3355 | 23 | 460 | 49% | 3364 | 69% |
|  |  | T1 | 3375 | 26 | 412 | 54% | 3317 | 63% |
|  |  | P1 | 3394 | 29 | 300 | 51% | 3390 | 68% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3025 | 24 | 506 | 50% | 3027 | 48% |
|  |  | T1 | 3119 | 26 | 428 | 53% | 3069 | 54% |
|  |  | P1 | 3131 | 30 | 312 | 48% | 3147 | 52% |