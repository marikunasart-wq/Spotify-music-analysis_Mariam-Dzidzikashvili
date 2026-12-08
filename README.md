# Music Genre Analysis

## Description

This project analyzes music tracks using supervised and unsupervised machine learning methods. The question is whether acoustic features can separate music genres.

## Dataset

Dataset source:

- Spotify Tracks Dataset (modified version given by the lecturer)
- https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset

The file must be in `data/spotify.csv`. The columns are separated by `;`. No other preparation is needed, because the notebook cleans the data.

## Project files

- `src/spotify_project.ipynb`: the notebook with all the code
- `src/Project.py`: the same code as a Python script
- `data/`: the dataset
- `figures/`: the figures used in the report
- `report.pdf`: the report
- `presentation.pdf`: the presentation

## Requirements

- Python 3.10 or newer
- pandas
- NumPy
- SciPy
- scikit-learn
- Matplotlib
- Seaborn
- ipykernel

## Installation

```
pip install -r requirements.txt
```

## How to run

1. Open `src/spotify_project.ipynb` in VS Code or Jupyter.
2. Click **Run All**. It can take a few minutes.
3. The figures are saved in the `figures` folder.

You can also run the script: `python src/Project.py`

## Reproducibility

The analysis uses `random_state=42` whenever the method supports a random seed. The clustering uses a random sample of 20,000 tracks with the same seed.

## Outputs

The notebook generates:

- supervised learning metrics;
- classification reports;
- confusion matrices;
- PCA visualizations;
- K-Means evaluation plots;
- cluster profiles;
- genre-cluster comparisons.

## Author

- Mariam Dzidzikashvili
