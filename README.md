# Robust Graph-Based Bot Detection in SNC

Final project for **Social Network Computing | Cybersecurity**, Faculty of Computer and Data Science, Alexandria National University.

We build two bot detectors on the MGTAB Twitter benchmark (a Logistic Regression on graph features and a 2-layer GCN) and test how reliable they stay when the graph edges change or the training labels are wrong. We then apply one defense (5-fold label cleaning).

## Dataset

- **MGTAB**: Multi-Relational Graph-Based Twitter Account Detection Benchmark
- Source: https://github.com/GraphDetec/MGTAB (offline copy only, not included here; see `data/README.md`)
- Relationship used: **mention** (type 2), directed
- After cleaning: 10,199 nodes (7,451 humans, 2,748 bots), 110,868 mention edges (3,648 self-loops removed)

## Experiment settings

| Item | Value |
|---|---|
| Split | stratified 70/30, seed 42 (7,139 train / 3,060 test) |
| Baseline | Logistic Regression on 8 graph features (log1p, standardized, balanced class weight) |
| GCN | 2 layers, 64 hidden, dropout 0.5, 200 epochs, Adam lr 0.01, weight decay 5e-4, balanced loss |
| Task 3 (edges) | delete / add 5% and 10% of test-touching edges, seeds 0-2, models frozen |
| Task 4 (labels) | bot-to-human 10% and 20%, mixed 20%, seeds 0-2, training labels only |
| Task 5 (defense) | 5-fold training-label cleaning, then retrain |
| Threshold | 0.5 |

## Main results (bot class, mean of 3 seeds for attacked rows)

| Condition | LR F1 | GCN F1 |
|---|---|---|
| Clean | 0.537 | 0.748 |
| Edges -10% | 0.533 | 0.750 |
| Edges +10% | 0.158 | 0.605 |
| Poison 10% | 0.537 | 0.702 |
| Poison 20% | 0.535 | 0.246 |
| Poison 20% + defense | 0.532 | 0.482 |

(Source: `results/tables/Task6_Comparison_Table.csv`.)

The baseline breaks when fake edges are added; the GCN breaks when training labels are wrong. Full precision/recall/F1 and confusion matrices are in the report.

## Repository structure

```
notebooks/SNC_Final_Notebook.ipynb   Tasks 1-6 (runnable, Colab-ready)
report/                              Final PDF report
docs/Project_Brief.pdf               Original assignment
results/tables/                      Result CSVs
results/figures/                     Plots (PNG)
results/gephi/                       GEXF files and Gephi screenshots
data/                                Put MGTAB here (not committed)
```

## How to run

**Google Colab (as we ran it):**
1. Put the extracted MGTAB `.pt` files in `MyDrive/MGTAB`.
2. Open `notebooks/SNC_Final_Notebook.ipynb` in Colab and run all cells.
3. Results are written to the working folder and copied to `MyDrive/SNC_Tasks3_6`.

**Locally:**
```bash
pip install -r requirements.txt
jupyter notebook notebooks/SNC_Final_Notebook.ipynb
```
The notebook mounts Google Drive in its first cells. Locally, comment out the `google.colab` lines and set `DATA` to your `data/` folder.

## Gephi

`results/gephi/` holds the three GEXF files written by the notebook (`MGTAB_clean.gexf`, `MGTAB_clean_top300.gexf`, `MGTAB_after_edges_top300.gexf`), the Gephi projects (`.gephi`) and the screenshots. Layout: ForceAtlas 2 with Prevent Overlap. The top-300 views before and after the 10% edge deletion are coloured by class and by community.

## Ethics

A bot label does not prove malicious activity. Automated accounts can be harmless, and every false positive is a real person, so flags need human review. Only an offline copy of a public benchmark was used. No real account or live system was touched.

## Team and contributions

| Member | Contribution |
|---|---|
| Sabrina Hossam Eldine | Task 4: label poisoning (controlled label errors in the training data, retraining, evaluation on clean test data) |
| Lamice Ossama | Task 1: graph preparation and analysis (cleaning, metrics, communities, Gephi visualisation) |
| Maryam Islam | Task 2: the two bot detectors (Logistic Regression baseline and GCN) on the fixed split |
| Zeyad Mohamed | Task 3: structural robustness (random edge deletion and addition, frozen models) |
| Mahmoud Samir | Task 6: interpretation, comparison table, before/after graph views, limitations |
| Abdelrahman Tamer | Task 5: the defense (5-fold training-label cleaning) and its before/after comparison |

## References

Shi et al. (2023), MGTAB, arXiv:2301.01123. Kipf and Welling (2017), GCN, ICLR. Blondel et al. (2008), Louvain. See the report for the full list.
