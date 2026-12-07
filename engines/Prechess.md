# Engine: Prechess

Author: José Lauro Strapasson & Arthur Matheus.

Home: https://github.com/arturoiochoam/Prechess-UCI

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.9.9 | 2026-08-08 | 386 | 429 | 394 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.9.9 | 2026-08-08 | 356 | 355 | 348 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.7.9.9 | 2026-08-08 | 377 | 358 | 386 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Prechess+<version>&body=###%20Engine%20name%0APrechess%0A%0A###%20Version%0A0.7.9.9" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 07:05:08



## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.7.9.9 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 394 | 43 | 190 | 41% | 521 | 40% |
|  |  | T1 | 386 | 43 | 212 | 35% | 629 | 37% |
|  |  | P1 | 348 | 51 | 112 | 47% | 425 | 55% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 429 | 42 | 232 | 36% | 765 | 37% |
|  |  | T1 | 358 | 45 | 172 | 37% | 547 | 46% |
|  |  | P1 | 355 | 50 | 116 | 52% | 440 | 59% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 386 | 43 | 178 | 45% | 432 | 44% |
|  |  | T1 | 377 | 46 | 180 | 36% | 586 | 39% |
|  |  | P1 | 356 | 51 | 122 | 50% | 400 | 48% |