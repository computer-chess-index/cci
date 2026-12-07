# Engine: Scuff

Author: Kevin Lu

Home: https://github.com/kevlu8/Scuff

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.1 | 2026-03-02 | 1975 | 2349 | 2457 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.1 | 2026-03-02 | 2086 | 2417 | 2464 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.1 | 2026-03-02 | 2130 | 2425 | 2529 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Scuff+<version>&body=###%20Engine%20name%0AScuff%0A%0A###%20Version%0A0.1" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 07:17:29



## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2457 | 31 | 392 | 50% | 2446 | 23% |
|  |  | T1 | 2529 | 26 | 502 | 51% | 2527 | 31% |
|  |  | P1 | 2464 | 38 | 236 | 51% | 2449 | 26% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2349 | 29 | 410 | 51% | 2330 | 26% |
|  |  | T1 | 2425 | 26 | 516 | 50% | 2431 | 22% |
|  |  | P1 | 2417 | 34 | 344 | 56% | 2286 | 19% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 1975 | 30 | 404 | 47% | 2007 | 20% |
|  |  | T1 | 2130 | 24 | 620 | 49% | 2138 | 22% |
|  |  | P1 | 2086 | 36 | 284 | 49% | 2128 | 22% |