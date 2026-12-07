# Engine: Miguedrez

Author: Manuel Felipe Gamallo Rivero

Home: https://github.com/arturoiochoam/Miguedrez-UCI

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.95.11.5 | 2026-08-16 | 799 | 1014 | 1095 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.95.11.5 | 2026-08-16 | 819 | 1046 | 1099 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 0.95.11.5 | 2026-08-16 | 814 | 986 | 1123 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Miguedrez+<version>&body=###%20Engine%20name%0AMiguedrez%0A%0A###%20Version%0A0.95.11.5" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 06:48:20



## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 0.95.11.5 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 1123 | 32 | 350 | 48% | 1154 | 30% |
|  |  | P1 | 1099 | 40 | 214 | 49% | 1143 | 29% |
|  |  | E1 | 1095 | 30 | 362 | 48% | 1114 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 986 | 34 | 312 | 48% | 1014 | 29% |
|  |  | P1 | 1046 | 36 | 260 | 51% | 1089 | 30% |
|  |  | E1 | 1014 | 34 | 304 | 50% | 1089 | 33% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 814 | 38 | 264 | 50% | 818 | 30% |
|  |  | P1 | 819 | 48 | 152 | 49% | 938 | 29% |
|  |  | E1 | 799 | 38 | 280 | 52% | 818 | 20% |