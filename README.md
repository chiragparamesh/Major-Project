# MLBFD: Machine Learning-Based Financial Fraud Detection

MLBFD simulates UPI payments with virtual balances. The server checks transfer rules and can combine seven trained models with those checks. A high-risk payment can require both an email code and a Telegram code.

**Fresh checkout.** You can run the simulated account and payment flow without sending messages. The trained models, datasets, credentials and local database are excluded from Git. When no models load, the [predictor](backend/predictor.py) returns a fallback score. A working payment screen alone does not verify model inference.

[![MLBFD CI](https://github.com/chiragparamesh/Major-Project/actions/workflows/ci.yml/badge.svg)](https://github.com/chiragparamesh/Major-Project/actions/workflows/ci.yml)

## Highlights

- Dual-channel OTP (email + Telegram bot) for signup, new-device login, fraud step-up, PIN change/reset and account delete
- Separate 6-digit login and payment PINs, with payments limited to registered, active users
- 22 engineered features for XGBoost, Random Forest, Logistic Regression, Isolation Forest, DNN (focal loss), LSTM + attention, Autoencoder
- Verdicts: APPROVED / APPROVED_WITH_WARNING / REQUIRES_2FA / BLOCKED, with a signed single-use freeze link
- Web user and admin portals, an Android WebView app and two older native Flutter clients
- Free to run: Flask + SQLite + Waitress, optional Cloudflare tunnel or same-network sharing

## Run a local demo on Windows

Use Python 3.11, the version in [CI](.github/workflows/ci.yml). Start PowerShell in a fresh checkout so the migration test cannot touch an existing demo database.

```powershell
py -3.11 -m venv backend\.venv
.\backend\.venv\Scripts\python.exe -m pip install -r backend\requirements.txt "pyarrow==15.0.2"
if (!(Test-Path .env)) { Copy-Item .env.example .env }
```

In the root `.env` file, give `MLBFD_SECRET_KEY`, `JWT_SECRET_KEY` and `HASH_PEPPER` separate random values. Run `.\backend\.venv\Scripts\python.exe -c "import secrets; print(secrets.token_hex(32))"` once per value. Keep the values private. For local testing, set the following options and leave the live delivery credentials blank.

```dotenv
HOST=127.0.0.1
DATABASE_URL=sqlite:///mlbfd.sqlite3
EMAIL_DRY_RUN=true
TELEGRAM_DRY_RUN=true
TELEGRAM_POLLING_ENABLED=false
```

```powershell
.\backend\.venv\Scripts\python.exe scripts\smoke_test.py
.\backend\.venv\Scripts\python.exe serve.py
```

The smoke test uses a temporary database, mock senders and forced fraud decisions. Look for `14/14 PASS`. The second command starts the web server. Open [registration](http://127.0.0.1:5000/register), [login](http://127.0.0.1:5000/user/login) or the [local admin portal](http://127.0.0.1:5000/admin). Stop the server with Ctrl+C before changing `.env`.

For real OTP delivery, follow [OTP setup](OTP_SETUP.md). Dry-run mode sends no codes to a phone or inbox. For a local-only run, use `serve.py` as above. The Windows batch launcher also starts a public tunnel when it finds `cloudflared`.

## Choose a phone client

| Client | Purpose |
|---|---|
| [MLBFD Android app](flutter_app/mlbfd_app/README.md) | Supported phone app. Opens the web portal and provides native QR scanning and location access. |
| [Sender](flutter_app/sender_app/README.md) | Older native client for sending virtual payments. |
| [Receiver](flutter_app/receiver_app/README.md) | Older native client for payment QR codes, balance and history. |

Download `mlbfd-app.apk` from [Releases](https://github.com/chiragparamesh/Major-Project/releases/latest). A phone cannot reach a server bound to `127.0.0.1`. For a shared demo, set `HOST` to the laptop’s address on a trusted local network, restart the server and follow the [phone guide](README_PHONE_APP.md). Two active accounts are needed for a transfer.

## Check the backend

Run `.\backend\.venv\Scripts\python.exe -m pytest -q` in a disposable checkout. The suite includes tests that rely on files outside Git. [conftest.py](conftest.py) isolates the usual database, but the [migration test](tests/test_part2_user_model.py) searches for an actual `mlbfd.sqlite3` file. Start and stop the demo server once in that disposable checkout to create one. The simulator test also overwrites its local Parquet file with a 5,000-row test sample. Keep your training files separate.

| Symptom | What to check |
|---|---|
| Pandas cannot find a Parquet engine | Run `python -c "import numpy, pyarrow; print(numpy.__version__, pyarrow.__version__)"` in the activated environment. PyArrow 26.0.1 rejects NumPy 1.26.4. The install command above selects PyArrow 15.0.2 for this environment. |
| Missing clean data files | Check the input paths and generation steps below. Installing a Parquet reader does not create the data. |
| Empty model metrics, missing thresholds or no SHAP explainer | Check that training, calibration and fusion completed and that inference reads the same model directory. A benchmark can complete using the fallback score. |

## Prepare the full model pipeline

Use a separate training checkout. The following steps describe the paths the current scripts use. They matter when moving the project between computers.

1. [The loader](backend/data_loader.py) expects `D:\Major Project\Datasets`. Place the PaySim file `PS_20174392719_1491204439457_log.csv` and IEEE-CIS `train_transaction.csv` in `Tier1`. It also reads `Tier1\train_identity.csv` when available. Place the BAF file `Base.csv` in `Tier2`. See the [data audit](DATA_AUDIT.md).
2. From the repository root, activate the backend environment with `.\backend\.venv\Scripts\Activate.ps1` and run `python data_loader.py`. Check for `paysim_clean.parquet`, `ieee_clean.parquet` and `baf_clean.parquet` in the repository's `data/` directory.
3. Run `python upi_simulator.py`. The [simulator](backend/upi_simulator.py) writes `backend/data/simulator_clean.parquet`. The [trainer](backend/train_all_models.py) reads `data/simulator_clean.parquet`. Copy the generated training file to that location before training.
4. Run `python train_all_models.py`, then `python calibrate_and_tune.py` and `python learned_fusion.py`. Training replaces existing model outputs. Look in `backend/models/` for the weights, scaler, metrics, feature order, `operating_thresholds.json` and `fusion.json`.
5. Check `get_models_directory()` in [backend/predictor.py](backend/predictor.py). Inference uses the fixed path `D:\Major Project\MLBFD\backend\models`, even if you cloned elsewhere. Verify model loading before interpreting accuracy or latency.

## More documentation

[Project details (PDF)](docs/MLBFD_Complete_Project_Details.pdf) · [Architecture](PROJECT_HANDOFF.md) · [Accuracy and latency](ACCURACY_REPORT.md) · [Local network](README_LAN.md) · [Hosting](README_HOSTING.md) · [Native APK guide](README_APK.md)
