# Training the AVISO risk map (Kaggle)

This is the team's Kaggle notebook, revised on 2026-12-05. It keeps the original method (pandas, cKDTree grouping,
KDE with a 50 m bandwidth, weight 1 + ln(Times Seen), and the bandwidth comparison) and fixes these issues:
1. **Top 10% was taken twice.** The old notebook saved only its top 10% squares, and the apps then flagged the top
   10% of those, so riders saw the top 1%. Now the file holds all scored road squares, and the apps flag the same top
   10% that the evaluation checks.
2. **"Chance" was measured over buildings and water.** It's now measured over ridden roads, using `rides.json`.
3. **Times Seen leaked from the test days.** It's now counted from the training rows only: rides that passed the
   hazard, with saves of one ride less than 30 s apart counted as one pass (the server's rule).
4. **Other fixes:** the evaluation splits now match Table 25, the version date is automatic, the grid is fixed, and
   the output names are the ones the apps read. A built-in check confirms the apps will show the same squares.

## Files
| File | What it is |
|---|---|
| `aviso_risk_map_retrain.ipynb` | The notebook. Run it top to bottom. |
| `data/hazard_logs.csv` | The admin **Hazard Logs → Export CSV** file: 931 saves, Oct 11 – Nov 21, 2026 |
| `data/rides.json` | The GPS paths of the rides (117) |

The data was exported on 2026-12-05, read-only, from the live database. **`data/` is not committed to git**,
because it holds the riders' GPS paths. Share it directly with the teammate.

A newer admin CSV export also works. The notebook reads every `*hazard_logs*.csv` file it finds and counts
repeated rows once. If you use newer data, the ride paths must also be exported again.

## Steps in Kaggle
1. **Create a dataset:** go to *Datasets* → *New Dataset* and upload `hazard_logs.csv` and `rides.json`. Set it to **Private**.
2. **Import the notebook:** go to *Code* → *New Notebook* → *File* → *Import Notebook* and choose `aviso_risk_map_retrain.ipynb`.
3. **Add the data:** in the right panel, use *Add Input* to add the dataset.
4. **Run it:** use *Run All*. It takes about 10 seconds and needs no GPU or internet.
5. **Download the outputs** from */kaggle/working*:
   - `aviso_prediction.json`: the risk map for both apps
   - `aviso_risk_road_cells.json`: the road squares for both apps
   - `aviso_risk_params.json`: the settings and the high-risk cut-off
   - `evaluation.json`: the Table 25 results
   - `bandwidth_comparison.csv`: the bandwidth table
   - `figure_risk_map.png`, `figure_evaluation.png`: figures for the manuscript

## Expected results (local run, 2026-12-05, same data)
These are the numbers the local run printed. If Kaggle prints different numbers, the data or the code changed.
- **Split (a)**, Table 25: train Oct 11 – Nov 15, test Nov 17–18
  - hazards inside high-risk areas: **30 of 82 (37%)**
  - share expected by chance: **13.0% (272 of 2,085 road squares)**
  - lift: **2.8×**
  - new locations caught: **14 of 61 (23%)**, lift 1.8×
- **Split (b)**, a check: train Oct 11 – Nov 18, test Nov 19–21
  - hazards inside high-risk areas: 21 of 77 (27%)
  - share expected by chance: 12.9%
  - lift: 2.1×
  - new locations caught: 10 of 51 (20%), lift 1.5×
- **Final map**, all data: 931 saves → 580 hazards, 3,787 road squares, **378 high-risk squares** (score ≥ 1.413)

## The method in one paragraph (for Chapter 3)
The risk map is a kernel density estimation (KDE) hotspot map. Saves of the same hazard type within 10 m (pothole),
25 m (excavation) or 30 m (barrier) are grouped into one hazard. Times Seen is the number of ride passes over it.
Each hazard adds a Gaussian weight (σ = 50 m, up to 150 m away) of 1 + ln(Times Seen) to the 25 m road squares
around it, and a square's score is ln(1 + total). Road squares are the squares a recorded ride or a saved hazard
passes through. The top 10% of road squares are the high-risk areas. To evaluate it, the map was built from the
earlier days only and tested on hazards from later days it never saw. The final map uses all the data.
