# Human–AI task allocation: case-level evidence

Code accompanying the manuscript on allocating cases between an AI model and human reviewers
(fraud review on the FiFAR benchmark; real human classifications on ImageNet-16H).

> Status: manuscript in preparation. Title, authors and DOI will be added on submission.

## What is here
| Path | Content |
|---|---|
| `notebooks/04_case_level_rerun.ipynb` | The full analysis, run top to bottom (all stages) |
| `results/tables/` | Aggregate result tables (no case-level or participant-level data) |
| `figures/` | Figures 1–3 (PNG and PDF) |
| `data/` | Empty. See `data/README.md` for where to get the data |

## What is not here
Raw data. FiFAR is public (CC BY) and ImageNet-16H may not be redistributed, so you download both yourself.

## Reproduce
1. Open `notebooks/04_case_level_rerun.ipynb` in Google Colab and mount Google Drive.
2. Replace `YOUR_PROJECT_FOLDER` (several cells) with your own Drive folder. Put the ImageNet-16H files in a subfolder `IMAGENET16H` (see `data/README.md`). FiFAR is downloaded automatically from figshare and checked by md5 hash.
3. Run all cells. Stages are resumable: results and caches are written to `case_level_results/` in that folder, so an interrupted run continues where it stopped.
4. Seeds are fixed. A second full run reproduced every printed number of the first, including the bootstrap intervals.

The figure cell uses numbers copied from the printed tables of the same notebook; re-check them if you change any stage.

Environment of the reported run (Google Colab): Python 3.13.18; package versions are pinned in `requirements.txt`.

## Analysis plan
The model-selection rule and the validation month were written into the notebook (markdown cell "Locked analysis plan, stage 4b") before the selection run. The date/hash line in that cell was left blank and no external timestamp was recorded, so the plan cannot be independently timestamped.

## Notes on the notebook
- Stage A and stage B of the ImageNet-16H analysis are earlier versions, kept for transparency. Reported results come from stage B2 and stage C (DenseNet161). Stage A used the AlexNet predictions.
- Capacity labels 0.1/0.3/0.6 in the ImageNet-16H tables correspond to realised human shares of 12.1%, 30.2% and 60.4% of the images.
- The public notebook omits exploratory data-listing cells, because their output showed raw ImageNet-16H rows.

## Licences
- Code: MIT (`LICENSE`).
- Result tables and figures: CC BY 4.0.
- Data: governed by the original dataset terms, not by this repository.

## Citation
See `CITATION.cff`. Please also cite the FiFAR and ImageNet-16H papers.

## AI assistance
Analysis code was written with the help of Claude (Anthropic) and independently reviewed by a separate Claude instance; exact model names and versions: <TO CONFIRM BEFORE PUBLISHING>. The author is responsible for the code and results.
