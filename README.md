# AI-101 Machine Learning Assignment: Three Data Modalities

**Name:** Hafiz Haris Ahmed Siddiqui
**Roll No:** 70174913
**Section:** A
**Instructor:** Dr. Muhammad Awais

## Tasks

| Pool | Task | Folder | Report |
|---|---|---|---|
| A (numerical) | A2: Concrete compressive strength (regression) | `A2_Concrete_Strength/` | `A2_Concrete_Strength/report/70174913_A2_Report.pdf` |
| B (numerical + text) | B2: Wine critic score prediction (regression) | `B2_Wine_Reviews/` | `B2_Wine_Reviews/report/70174913_B2_Report.pdf` |
| C (sequence-to-sequence) | C3: Image captioning (CNN + LSTM) | `C3_Image_Captioning/` | `C3_Image_Captioning/report/70174913_C3_Report.pdf` |

## How to run

1. Open the notebook of a task in Google Colab (`A2_notebook.ipynb`, `B2_notebook.ipynb`, `C3_notebook.ipynb`).
2. Install the packages in `requirements.txt` (Colab already has most of them).
3. Get the data as described in the `data/README.md` of each task folder (the datasets are not committed):
   - A2: loaded automatically with `ucimlrepo` (UCI id 165).
   - B2: download `winemag-data-130k-v2.csv` from Kaggle (`zynicide/wine-reviews`) and upload it next to the notebook.
   - C3: download Flickr8k from Kaggle (`adityajn105/flickr8k`) into `/content/data` (needs a GPU runtime and Google Drive for caching features).
4. Run all cells from top to bottom (**Runtime, Run all**). The random seed is 42 in every task.

## Repository structure

Each task folder contains the notebook with saved outputs, `figures/`, `report/` (PDF and LaTeX source in `report/source/`), and `data/README.md`.

## AI use

See `AI_DISCLOSURE.md`.
