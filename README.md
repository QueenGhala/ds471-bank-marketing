# DS-471 Bank Marketing Prediction

Predict whether a bank client will subscribe to a term deposit. The project compares logistic regression, a decision tree, a random forest, and a neural network on a stratified held-out test set.

- [Executed notebook](Bank_Marketing_Analysis.ipynb) contains the full workflow, plots and results.
- [Project report](DS471_Project_Report_Bank_Marketing.docx) explains the methods and compares the models.
- [Results](results.json) contains the split, model settings and evaluation metrics.

## Reproduce the analysis

Use Python 3.12 from the repository root.

```sh
python -m pip install -r requirements.txt
```

Open the notebook in VS Code or install JupyterLab with `python -m pip install jupyterlab` and launch it from the repository root with `python -m jupyterlab`. Run all cells from top to bottom. Running the grid searches and neural-network experiments can take several minutes. The notebook writes charts to `figures/` and updates `results.json`. The default grid search uses four worker threads. To use fewer threads, set `DS471_JOBS` before starting the notebook.

## Dataset

[Bank Marketing](https://doi.org/10.24432/C5K306), S. Moro, P. Rita, and P. Cortez (2014), UCI Machine Learning Repository. The included `bank-additional-full.csv` is UCI's unmodified 41,188-row file, distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
