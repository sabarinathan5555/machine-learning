# Machine Learning

A home for machine-learning notebooks, experiments, and supporting code created in Google Colab or locally.

## Save a Google Colab notebook here

1. Open the notebook in Google Colab.
2. Select **File → Save a copy in GitHub**.
3. Choose `sabarinathan5555/machine-learning` and the `main` branch.
4. Save the notebook under `notebooks/` and add a short commit message.

To add a notebook you have already downloaded, use the repository **Add file → Upload files** button on GitHub and upload the `.ipynb` file.

## Suggested layout

```text
notebooks/   # Colab/Jupyter notebooks (.ipynb)
src/         # Reusable Python code
data/        # Small sample data only; keep large/private data elsewhere
```

## Working with the code

Notebooks can be opened directly in Google Colab. For reusable code, keep Python modules in `src/` and import them from your notebooks as needed.

## Data and secrets

Do not commit passwords, API keys, personal information, or large datasets. Use Google Drive or another appropriate storage location for private or bulky files.
