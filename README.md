# Cerebroid

**A pre-operative “virtual molecular biopsy” for brain tumours, one that knows when you still need a real one.**

**Live demo: [cerebroid-app-yoc9.onrender.com](https://cerebroid-app-yoc9.onrender.com)** · sign in with `evaluator` /
`vbx-eval-fcd664d1` (hosted on a free tier: the first load after a quiet spell can take about a minute)

Cerebroid reads a glioma patient’s MRI together with their age and sex and estimates the molecular markers that
define the tumour (IDH mutation, 1p/19q co-deletion, WHO grade, MGMT methylation). It explains what drove each
estimate, says how stable it is, and tells the doctor when *not* to rely on it and which lab test to order next.

> Research decision-support prototype, trained on public de-identified data. Not a diagnostic device.

## Why

Since the WHO 2021 classification, a diffuse glioma’s type and treatment depend on molecular markers. Those markers
come from tissue, so they arrive after a biopsy or surgery, often days to weeks later. Before the operation, the
team has only the MRI. Cerebroid turns that MRI into a measured estimate, and is explicit about its uncertainty
instead of giving one confident number.

## What it does

- **Molecular profile from MRI + age + sex.** One call per marker with how likely it is and the range across models.
- **Stability verdicts.** Each marker is scored by a panel of 5 to 10 equally good models. A call is **Stable** only
  when the models agree, the scan resembles the training data, and the answer is not a near coin flip; otherwise it
  is **Contested** or **Arbitrary** and the app says to confirm with tissue.
- **Safety flags.** “Unlike training scans” for out-of-distribution input, “Close call”, “MRI can’t tell” for markers
  the MRI carries no signal for, a grade 4 alert tuned on cross-validation, and a check that flags calls which
  together fit no WHO 2021 tumour type.
- **Explanations.** LIME and grouped-perturbation evidence show which tumour regions and inputs drove each call,
  painted onto the tumour in the 3D MRI viewer.
- **Known lab results.** A result the doctor already has (for example IDH from an earlier biopsy) re-scores the
  other markers with model sets trained to use it.
- **Next step.** Which WHO 2021 tumour types are still possible and the single lab test that would settle the most.
- **Tumour board briefing.** A one-page printable report with every estimate, warning and the model versions used.
- **Upload your own study.** Four skull-stripped sequences plus a tumour mask, processed in an isolated worker.

## How it works

1. **Features.** Radiomics-style shape, intensity and texture features are extracted from T1, T1-contrast, T2 and
   FLAIR inside each tumour region (enhancing tumour, necrotic core, edema), plus composition descriptors.
2. **Model sets (Rashomon sets).** About 24 candidates per marker (LightGBM, ExtraTrees, Elastic-Net logistic
   regression; varied settings, seeds and feature subsets) are scored independently with repeated cross-validation
   on training patients only. Every model within 3% of the best log-loss is kept and calibrated.
3. **Verdicts.** Per patient, agreement and spread across the set give the stability verdict, then the
   out-of-distribution and close-call checks apply.
4. **Variants.** Separate sets for MRI only, patient information only, and “given a known IDH result” show what
   each source contributes on its own.
5. **Integrity.** Every model file is verified against a sha256 manifest before it is loaded, and every result is
   recorded in a hash-chained audit log with the exact model version and input hash.

Training data: 395 patients from UCSF-PDGM plus 116 patients from TCGA (many US hospitals), one scan per patient,
split by patient before any training.

## Results on unseen patients

| Held-out test set | Patients | IDH AUC | Grade AUC |
|---|---|---|---|
| Same hospital (UCSF-PDGM) | 99 | 0.98 | 0.99 |
| Other US hospitals (TCGA) | 51 | 0.99 | 0.95 |

AUC is the chance a positive patient is ranked above a negative one (0.5 is guessing, 1.0 is perfect). Training on
several hospitals raised IDH accuracy at unseen hospitals from 80% to 91%. MGMT cannot be read from MRI, so the app
says so instead of guessing, and 1p/19q co-deletion is a known weak point. Full details in
[docs/LIMITATIONS.md](docs/LIMITATIONS.md) and the notebooks in [ml/notebooks](ml/notebooks).

## Quick start

```bash
cp .env.example .env
# set JWT_SECRET_KEY in .env to a random value of 32+ characters:
python -c "import secrets; print(secrets.token_urlsafe(48))"
docker compose up --build
```

Open `http://localhost:8080` and sign in with the demo account `evaluator` / `vbx-eval-fcd664d1`. Three held-out
demo patients are loaded at start-up. Local development without Docker, the other demo accounts, configuration and
deployment are in [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

## Tech stack

- **Backend:** Python 3.11, FastAPI, Pydantic v2, SQLAlchemy 2 + Alembic, PostgreSQL, structlog
- **ML:** scikit-learn, LightGBM, SimpleITK, nibabel, pandas, numpy, pandera
- **Frontend:** React, Vite, TypeScript, Tailwind, NiiVue (WebGL MRI viewer)
- **Ops:** Docker Compose, nginx, Render
- **Quality and security:** pytest, ruff, mypy, bandit, gitleaks, pip-audit; argon2id passwords, rotating refresh
  tokens, rate limits, strict CSP, sandboxed upload parsing

## Project structure

```
ml/         feature extraction, training and evaluation (notebooks and pipeline)
artifacts/  trained model sets, sha256 manifest, feature tables, metrics
backend/    FastAPI service (api, domain logic, upload ingest, database) and tests
frontend/   React + NiiVue client
ops/        nginx and Render container setup
docs/       API reference, deployment, limitations, data provenance, design decisions
```

## Documentation

- [docs/API.md](docs/API.md): endpoints, authentication and error codes
- [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md): running locally, configuration, tests, model artifacts, hosting
- [docs/LIMITATIONS.md](docs/LIMITATIONS.md): known limitations of the models and the app
- [docs/DATA_PROVENANCE.md](docs/DATA_PROVENANCE.md): data sources, counts, exclusions and checksums
- [AI_USAGE.md](AI_USAGE.md): AI tools used during development and what they produced

## Data and licences

| Resource | Use | Licence |
|---|---|---|
| UCSF-PDGM (TCIA) | MRI volumes, tumour segmentations, clinical data and molecular labels for training and testing | CC BY 4.0 |
| BraTS 2020 training set (TCGA-GBM/LGG scans; Menze 2015, Bakas 2017, 2018) | External validation scans and segmentations; only derived features are included | TCIA CC BY 3.0; BraTS citation terms |
| cBioPortal `lgggbm_tcga_pub` (Ceccarelli et al., Cell 2016) | External validation labels | TCGA open access |
| NCI Genomic Data Commons | Demographics of the external validation patients | NIH open access |
| Python and JavaScript packages | Runtime dependencies | MIT / BSD / Apache-2.0 |

No synthetic data is used by any model.

## Authors

Built by **Tanish Kuvar** and **Aman Mishra** (team Void). Cerebroid won **2nd place at Manipal Hackathon 2026**
in the “From Image to Clinical Story” track.
