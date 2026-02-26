## Cursor Cloud specific instructions

### Project overview

Python ML project for credit risk (default) prediction using XGBoost. No web services, APIs, or databases — pure notebook/script-based data science workflow. See `docs/PROJECT_README.md` for full details.

### Running the project

- **Virtual environment**: `source /workspace/venv/bin/activate`
- **Predict script** (hello-world): `python scripts/predict.py` (runs from repo root)
- **Notebooks**: execute in order — `1_EDA.ipynb` → `2_model_pipeline.ipynb` → `3_prediction.ipynb`. Use the `venv` Jupyter kernel.
  - Notebook 2 trains 6 ML models with hyperparameter tuning and takes ~15 minutes.
  - Notebooks 1 and 3 complete in under 30 seconds.

### Important caveats

- **scikit-learn version**: The serialized model (`models/model_xgboost.pkl`) was trained with `scikit-learn==1.6.1`. Using `scikit-learn>=1.7` causes `AttributeError: Can't get attribute '_RemainderColsList'` when loading the pickle. The `requirements.txt` specifies `>=1.3.0`, so the update script pins `scikit-learn==1.6.1` explicitly.
- **XGBoost version warning**: Loading the model prints a deprecation warning about serialized model format. This is cosmetic and does not affect predictions.
- **No linter/formatter configured**: The repo has no `pyproject.toml`, `setup.cfg`, `.flake8`, or similar config. Standard `flake8` or `ruff` can be used ad-hoc.
- **Dataset encoding**: CSV uses `sep='\t'` and `encoding='utf-8'`; missing values are the literal string `"missing"`.
