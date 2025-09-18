# Economics World — Unified App (MME + Inter Micro + Game Theory)

A single Streamlit app that interweaves Mathematical Methods for Economics, Intermediate Microeconomics, and Game Theory into one mastery path with Learn / Explore / Assessment modes.

## Quick Start (Local)

```bash
pip install -r requirements.txt
streamlit run economics_world_app.py
```

## Deploy on Streamlit Community Cloud (no admin rights needed)

1. **Create a GitHub repo** (e.g., `economics-world`).
2. Add these files at the repo root:
   - `economics_world_app.py`
   - `requirements.txt`
   - `README.md` (this file)
3. Go to https://share.streamlit.io/ → **New app** → pick your repo/branch →
   - **Main file path**: `economics_world_app.py`
   - Click **Deploy**.

### Typical Repo Structure

```
economics-world/
├─ economics_world_app.py
├─ requirements.txt
└─ README.md
```

### Common Deployment Fixes

- **Blank page / ModuleNotFoundError** → Ensure `requirements.txt` is present and contains all packages.
- **Wrong main file path** → On the deploy form, set **Main file path** to `economics_world_app.py`.
- **Long install time** → Keep `requirements.txt` minimal (as above).
- **App needs secrets (not required here)** → Add them in the Streamlit Cloud **App settings → Secrets**.

### Update the app
- Commit & push changes to your repo. Streamlit re-deploys automatically on each push.