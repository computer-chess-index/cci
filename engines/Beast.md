# Engine: Beast

Author: Miloslav Macůrek

Home: https://github.com/maelic13/beast

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.3.3 | 2026-04-29 | 678 | 880 | 936 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.3.3 | 2026-04-29 | 659 | 913 | 967 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 3.3.3 | 2026-04-29 | 660 | 845 | 963 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Beast+<version>&body=###%20Engine%20name%0ABeast%0A%0A###%20Version%0A3.3.3" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 05:46:57



## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 3.3.3 | VLTC <sub>(2m24s+1.12s)</sub> | T1 | 963 | 32 | 430 | 49% | 1014 | 19% |
|  |  | P1 | 967 | 42 | 192 | 51% | 1008 | 27% |
|  |  | E1 | 936 | 36 | 308 | 45% | 1110 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | T1 | 845 | 33 | 432 | 45% | 956 | 16% |
|  |  | P1 | 913 | 47 | 162 | 47% | 1019 | 28% |
|  |  | E1 | 880 | 36 | 336 | 42% | 1108 | 16% |
|  | STC <sub>(8.0+0.08s)</sub> | T1 | 660 | 35 | 388 | 41% | 856 | 16% |
|  |  | P1 | 659 | 56 | 124 | 50% | 660 | 15% |
|  |  | E1 | 678 | 41 | 252 | 45% | 849 | 16% |