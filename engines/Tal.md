# Engine: Tal

Author: Chris Whittington

Home: https://github.com/ChrisWhittington/Chess-System-Tal-NNUE-2

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.07 | 2026-06-20 | 3156 | 3424 | 3479 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.07 | 2026-06-20 | 3247 | 3449 | 3497 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 2.07 | 2026-06-20 | 3260 | 3453 | 3502 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Tal+<version>&body=###%20Engine%20name%0ATal%0A%0A###%20Version%0A2.07" target="_blank">Submit new version</a>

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

Generated: 2026-12-06 10:03:52



## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 2.07 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3479 | 26 | 360 | 48% | 3491 | 76% |
|  |  | T1 | 3502 | 23 | 464 | 49% | 3505 | 82% |
|  |  | P1 | 3497 | 32 | 242 | 51% | 3487 | 77% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3424 | 24 | 434 | 49% | 3432 | 75% |
|  |  | T1 | 3453 | 22 | 492 | 52% | 3430 | 78% |
|  |  | P1 | 3449 | 31 | 242 | 49% | 3453 | 80% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 3260 | 25 | 440 | 53% | 3232 | 62% |
|  |  | P1 | 3247 | 29 | 308 | 49% | 3259 | 63% |
|  |  | E1 | 3156 | 23 | 496 | 47% | 3181 | 58% |