# Combined private-data machine-learning models

This folder contains the original three regressors plus `run_combined_private_models.py`, which trains/evaluates them on the combined group dataset.

## Run

From this folder:

```powershell
python -m pip install -r requirements.txt
python run_combined_private_models.py
```

The default run excludes rows flagged as simulated and uses leave-one-participant-out validation. To run an explicitly labelled sensitivity analysis that includes the simulated contributor, use:

```powershell
python run_combined_private_models.py --include-simulated
```

To decrypt a generated file locally with the same package key, for example:

```powershell
python run_combined_private_models.py --decrypt results/private_cv_predictions.enc --decrypted-output private_cv_predictions.csv
```

The script predicts `productivity_score` from phone hours, social-media hours, sleep, and stress. It compares Linear Regression, Random Forest (100 trees), and Gradient Boosting (100 estimators). Pseudonymous participant IDs are used only as validation groups, never as model inputs. Row-level predictions and fitted model files are encrypted with Fernet. Aggregate results and graphs are saved under `results/`.

The supplied combined-data result is: Linear Regression MAE 2.0414 / RMSE 3.0781 / R² -2.2936; Random Forest 1.3367 / 1.7980 / -0.1238; Gradient Boosting 1.3662 / 1.8162 / -0.1467. Random Forest ranks best by error, but the negative R² values and small number of contributors mean the comparison is exploratory.

The row-level private dataset is included for the group workflow. Keep the package private; do not upload it publicly without the contributors' informed permission and course approval. The generated Fernet key is local and must not be shared with the ZIP.
