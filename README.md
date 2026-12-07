# Load forecasting replication: Angular + Flask + Docker + CI

Replication of Moosbrugger et al., arXiv:2501.05000 (code: erc-fhv/loadforecasting, MIT), deployed as an Angular 22 frontend and a Flask 3.1.3 backend (DevOps Lab 13).

**Status:** Persistence baseline replicated (12.79 (1.13) vs paper 12.79 (1.13)). KNN and deep models pending. A passing status means "within tolerance of the paper", nothing more.

## Run locally
```powershell
# backend (use Python 3.11 to match Docker/CI)
cd backend; py -3.11 -m venv venv; .\venv\Scripts\Activate.ps1
python -m pip install -r requirements-dev.txt
python -m pytest -q
python app.py            # http://localhost:5000/api/hello
# frontend (Node 24+; Angular 22)
cd ..\frontend; npm install; npx ng serve   # http://localhost:4200
```
## Docker
```powershell
docker compose up --build -d
docker compose ps
docker compose down
```
## Regenerate results / static data
```powershell
cd backend
python -m ml.run_persistence path\to\london_loadprofiles_50households_each.pkl
python export_static.py ..\frontend\public\data
```
CI: `docker-build.yml` (images build), `ci.yml` (backend tests), `deploy-frontend.yml` (static frontend to Pages only; the backend is not deployed).
