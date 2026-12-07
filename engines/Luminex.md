# Engine: Luminex

Author: Cheng Chang

Home: https://github.com/changcheng967/Luminex

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.7.0 | 2026-11-27 | 3225<sub>(+422) | 3449<sub>(+303) | 3556<sub>(+273) |  |
| 6.6.0 | 2026-11-14 | 2803<sub>(+300) | 3146<sub>(+229) | 3283<sub>(+239) |  |
| 6.5.1 | 2026-11-07 | 2503<sub>(+450) | 2917<sub>(+500) | 3044<sub>(+555) |  |
| 6.5.0 | 2026-11-06 | 2053<sub>(+189) | 2417<sub>(+262) | 2489<sub>(+247) |  |
| 6.3.0 | 2026-10-27 | 1864<sub>(+117) | 2155<sub>(+35) | 2242<sub>(-64) |  |
| 6.1.0 | 2026-09-24 | 1747 | 2120 | 2306 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.7.0 | 2026-11-27 | 3303<sub>(+425) | 3486<sub>(+309) | 3590<sub>(+311) |  |
| 6.6.0 | 2026-11-14 | 2878<sub>(+243) | 3177<sub>(+177) | 3279<sub>(+219) |  |
| 6.5.1 | 2026-11-07 | 2635<sub>(+619) | 3000<sub>(+636) | 3060<sub>(+530) |  |
| 6.5.0 | 2026-11-06 | 2016<sub>(+99) | 2364<sub>(+132) | 2530<sub>(+205) |  |
| 6.3.0 | 2026-10-27 | 1917<sub>(+85) | 2232<sub>(+34) | 2325<sub>(+2) |  |
| 6.1.0 | 2026-09-24 | 1832 | 2198 | 2323 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.1.0 | 2026-09-24 | 1832 | 2198 | 2323 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

<a href="https://github.com/computer-chess-index/cci/issues/new?template=submit-version.yml&title=[VERSION]+Luminex+<version>&body=###%20Engine%20name%0ALuminex%0A%0A###%20Version%0A6.7.0" target="_blank">Submit new version</a>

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

Generated: 2026-12-07 06:43:27

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.1.0", "6.3.0", "6.5.0", "6.5.1", "6.6.0", "6.7.0"]
  y-axis "Elo Rating" 1700 --> 3600
  line "E1: STC (8.0+0.08s)" [1747, 1864, 2053, 2503, 2803, 3225]
  line "E1: LTC (60.0+0.60s)" [2120, 2155, 2417, 2917, 3146, 3449]
  line "E1: VLTC (2m24s+1.12s)" [2306, 2242, 2489, 3044, 3283, 3556]
  line "P1: STC (8.0+0.08s)" [1832, 1917, 2016, 2635, 2878, 3303]
  line "P1: LTC (60.0+0.60s)" [2198, 2232, 2364, 3000, 3177, 3486]
  line "P1: VLTC (2m24s+1.12s)" [2323, 2325, 2530, 3060, 3279, 3590]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3556 | 42 | 144 | 57% | 3492 | 73% |
|  |  | P1 | 3590 | 95 | 28 | 61% | 3494 | 71% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3449 | 34 | 212 | 54% | 3421 | 77% |
|  |  | P1 | 3486 | 42 | 136 | 49% | 3486 | 75% |
|  | STC <sub>(8.0+0.08s)</sub> | E1 | 3225 | 29 | 332 | 52% | 3193 | 58% |
|  |  | P1 | 3303 | 32 | 256 | 52% | 3276 | 66% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3279 | 42 | 144 | 52% | 3264 | 67% |
|  |  | E1 | 3283 | 33 | 248 | 51% | 3272 | 63% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3177 | 38 | 194 | 52% | 3160 | 53% |
|  |  | E1 | 3146 | 27 | 392 | 48% | 3160 | 55% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2878 | 33 | 266 | 52% | 2862 | 44% |
|  |  | E1 | 2803 | 33 | 276 | 51% | 2797 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3044 | 30 | 352 | 57% | 2974 | 43% |
|  |  | P1 | 3060 | 32 | 310 | 58% | 2982 | 44% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3000 | 45 | 168 | 55% | 2938 | 34% |
|  |  | E1 | 2917 | 26 | 454 | 48% | 2928 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2635 | 41 | 208 | 55% | 2580 | 33% |
|  |  | E1 | 2503 | 32 | 326 | 54% | 2446 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2530 | 50 | 144 | 52% | 2498 | 23% |
|  |  | E1 | 2489 | 41 | 208 | 53% | 2450 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2364 | 51 | 144 | 49% | 2388 | 19% |
|  |  | E1 | 2417 | 39 | 228 | 53% | 2379 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2016 | 46 | 164 | 48% | 2039 | 22% |
|  |  | E1 | 2053 | 41 | 200 | 52% | 2034 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2242 | 39 | 240 | 50% | 2236 | 18% |
|  |  | P1 | 2325 | 50 | 140 | 53% | 2303 | 24% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2232 | 45 | 176 | 53% | 2206 | 18% |
|  |  | E1 | 2155 | 42 | 204 | 51% | 2147 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1917 | 42 | 204 | 47% | 1948 | 21% |
|  |  | E1 | 1864 | 42 | 212 | 51% | 1856 | 16% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2323 | 63 | 80 | 50% | 2322 | 30% |
|  |  | E1 | 2306 | 44 | 182 | 49% | 2318 | 22% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2198 | 48 | 164 | 55% | 2136 | 18% |
|  |  | E1 | 2120 | 44 | 200 | 52% | 2088 | 16% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1832 | 44 | 212 | 59% | 1702 | 18% |
|  |  | E1 | 1747 | 40 | 250 | 55% | 1654 | 17% |