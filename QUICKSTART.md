# Quickstart

## 1) Create environment and install deps
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

## 2) Explore notebooks or scripts
jupyter notebook  # if notebooks exist

## 3) Run a sample training script (adjust to repo structure)
python train.py  # or the main script in the repo

## Notes
If a specific Python version is required, create the venv with it, e.g.:
python3.10 -m venv .venv && source .venv/bin/activate
