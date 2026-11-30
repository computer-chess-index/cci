# Engine: Luminex

Author: Cheng Chang

Home: https://github.com/changcheng967/Luminex

## Elo Ratings E1 <sub>(Ultra 7 265T (1.50 GHz) - E-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.7.0 | 2026-11-27 | 3289<sub>(+434) | 3501<sub>(+304) | 3609<sub>(+283) |  |
| 6.6.0 | 2026-11-14 | 2855<sub>(+303) | 3197<sub>(+232) | 3326<sub>(+232) |  |
| 6.5.1 | 2026-11-07 | 2552<sub>(+451) | 2965<sub>(+501) | 3094<sub>(+557) |  |
| 6.5.0 | 2026-11-06 | 2101<sub>(+191) | 2464<sub>(+262) | 2537<sub>(+247) |  |
| 6.3.0 | 2026-10-27 | 1910<sub>(+119) | 2202<sub>(+34) | 2290<sub>(-63) |  |
| 6.1.0 | 2026-09-24 | 1791 | 2168 | 2353 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings P1 <sub>(Ultra 7 265T (1.50 GHz) - P-Core)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.7.0 | 2026-11-27 | 3312<sub>(+438) | 3487<sub>(+319) | 3587<sub>(+312) |  |
| 6.6.0 | 2026-11-14 | 2874<sub>(+243) | 3168<sub>(+176) | 3275<sub>(+217) |  |
| 6.5.1 | 2026-11-07 | 2631<sub>(+617) | 2992<sub>(+631) | 3058<sub>(+531) |  |
| 6.5.0 | 2026-11-06 | 2014<sub>(+98) | 2361<sub>(+131) | 2527<sub>(+204) |  |
| 6.3.0 | 2026-10-27 | 1916<sub>(+84) | 2230<sub>(+34) | 2323<sub>(+1) |  |
| 6.1.0 | 2026-09-24 | 1832 | 2196 | 2322 |  |
 | | | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | cElo <sub>(∆ prev) | 

## Elo Ratings T1 <sub>(i5-7500T 2.70GHz)</sub>

| Version | Published | STC <sub>8.0+0.08s  | LTC <sub>60.0+0.60s | VLTC <sub>2m24s+1.12s | Comment |
| --- | --- | --- | --- | --- | --- |
| 6.1.0 | 2026-09-24 | 1832 | 2196 | 2322 |  |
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

Generated: 2026-11-30 05:40:15

## Ratings Verlauf E1 / P1

```mermaid
%%{init: {"theme":"base","themeVariables":{"seriesColors:['#a3a3a3','#222221','#faa371']}}}%%
xychart-beta
  x-axis ["6.1.0", "6.3.0", "6.5.0", "6.5.1", "6.6.0", "6.7.0"]
  y-axis "Elo Rating" 1700 --> 3700
  line "E1: STC (8.0+0.08s)" [1791, 1910, 2101, 2552, 2855, 3289]
  line "E1: LTC (60.0+0.60s)" [2168, 2202, 2464, 2965, 3197, 3501]
  line "E1: VLTC (2m24s+1.12s)" [2353, 2290, 2537, 3094, 3326, 3609]
  line "P1: STC (8.0+0.08s)" [1832, 1916, 2014, 2631, 2874, 3312]
  line "P1: LTC (60.0+0.60s)" [2196, 2230, 2361, 2992, 3168, 3487]
  line "P1: VLTC (2m24s+1.12s)" [2322, 2323, 2527, 3058, 3275, 3587]
```





## Detailed Evaluation Results

| Version | Time Control | Variant | Elo  | Range +/- | Matches | Score | Average Opponent Elo | Draws |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.7.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3587 | 95 | 28 | 61% | 3492 | 71% |
|  |  | E1 | 3609 | 44 | 132 | 58% | 3536 | 71% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 3487 | 49 | 104 | 50% | 3483 | 72% |
|  |  | E1 | 3501 | 44 | 128 | 56% | 3452 | 77% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 3312 | 47 | 124 | 56% | 3241 | 63% |
|  |  | E1 | 3289 | 38 | 204 | 55% | 3224 | 54% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.6.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 3326 | 34 | 224 | 51% | 3321 | 62% |
|  |  | P1 | 3275 | 42 | 144 | 52% | 3260 | 67% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 3197 | 27 | 376 | 48% | 3212 | 55% |
|  |  | P1 | 3168 | 40 | 174 | 52% | 3151 | 52% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2874 | 34 | 262 | 52% | 2857 | 45% |
|  |  | E1 | 2855 | 34 | 268 | 51% | 2844 | 38% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.1 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 3058 | 32 | 310 | 58% | 2978 | 44% |
|  |  | E1 | 3094 | 30 | 352 | 57% | 3024 | 43% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2992 | 45 | 168 | 55% | 2930 | 34% |
|  |  | E1 | 2965 | 26 | 454 | 48% | 2975 | 40% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2631 | 41 | 208 | 55% | 2576 | 33% |
|  |  | E1 | 2552 | 32 | 326 | 54% | 2495 | 33% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.5.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2527 | 50 | 144 | 52% | 2495 | 23% |
|  |  | E1 | 2537 | 41 | 208 | 53% | 2498 | 25% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2361 | 51 | 144 | 49% | 2387 | 19% |
|  |  | E1 | 2464 | 39 | 228 | 53% | 2425 | 27% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 2014 | 46 | 164 | 48% | 2037 | 22% |
|  |  | E1 | 2101 | 41 | 200 | 52% | 2083 | 26% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.3.0 | VLTC <sub>(2m24s+1.12s)</sub> | P1 | 2323 | 50 | 140 | 53% | 2300 | 24% |
|  |  | E1 | 2290 | 39 | 240 | 50% | 2283 | 18% |
|  | LTC <sub>(60.0+0.60s)</sub> | P1 | 2230 | 45 | 176 | 53% | 2203 | 18% |
|  |  | E1 | 2202 | 42 | 204 | 51% | 2195 | 15% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1916 | 42 | 204 | 47% | 1948 | 21% |
|  |  | E1 | 1910 | 42 | 212 | 51% | 1902 | 16% |
| --- | --- |--- | --- | --- | --- | --- | --- | --- |
| 6.1.0 | VLTC <sub>(2m24s+1.12s)</sub> | E1 | 2353 | 44 | 182 | 49% | 2365 | 22% |
|  |  | P1 | 2322 | 63 | 80 | 50% | 2321 | 30% |
|  | LTC <sub>(60.0+0.60s)</sub> | E1 | 2168 | 44 | 200 | 52% | 2136 | 16% |
|  |  | P1 | 2196 | 48 | 164 | 55% | 2136 | 18% |
|  | STC <sub>(8.0+0.08s)</sub> | P1 | 1832 | 44 | 212 | 59% | 1702 | 18% |
|  |  | E1 | 1791 | 40 | 250 | 55% | 1696 | 17% |