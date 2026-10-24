# API reference

All routes are served on one origin (`http://localhost:8080` with Docker Compose). The OpenAPI 3 description is at `/openapi.json`.

## Endpoints
| Method & path | Auth | Purpose |
|---|---|---|
| `GET /health` | none | Liveness |
| `GET /ready` | none | Readiness: database reachable and every marker's model set loaded, sha256-verified and warmed up; per-marker status included |
| `POST /api/v1/auth/login` | none | Username + password → access token (body) + refresh token (HttpOnly cookie) |
| `POST /api/v1/auth/refresh` | refresh cookie | Rotates the refresh token, returns a new access token |
| `POST /api/v1/auth/logout` | refresh cookie | Revokes the session |
| `GET /api/v1/auth/me` | Bearer | Current user |
| `GET /api/v1/cases` | Bearer | Cases visible to the user (public demo cases + own uploads), paginated |
| `GET /api/v1/cases/{id}` | Bearer | One case; another user's case returns 404 |
| `GET /api/v1/studies/{id}/profile` | Bearer | Molecular profile: per marker the call, probability range across the model set, stability verdict, model version and provenance. Optional `known=IDH:1` (repeatable) for lab results already known, and `view=imaging_only` / `view=clinical_only` to re-score with the MRI-only or patient-info-only model sets (a marker without that set is reported unavailable, never filled from another set). |
| `GET /api/v1/studies/{id}/reveal` | Bearer | Demo cases only: the dataset's true lab results (`provenance: measured`), for checking predictions. Never used by `/profile`. |
| `GET /api/v1/studies/{id}/evidence?marker=IDH` | Bearer | Which input groups drove that marker's call (grouped perturbation against the training-cohort median), whether each supports or contradicts the call, and how much the models agree on why. Accepts the same `known=` values as `/profile`. |
| `GET /api/v1/studies/{id}/doubt?marker=IDH` | Bearer | Why that marker's call is uncertain, split into model disagreement, closeness to the decision boundary, distance from the training patients, missing inputs and weak imaging signal; each rated low/medium/high with the action it calls for. Accepts `known=`. |
| `GET /api/v1/studies/{id}/tipping?marker=IDH` | Bearer | For each clinician-verifiable input (age, tumor volume, enhancing and necrotic share, edema-to-core ratio): the nearest plausible value that flips the majority call, and the call across the whole plausible range. Model sensitivity, not cause. Accepts `known=`. |
| `GET /api/v1/studies/{id}/falsification?marker=IDH` | Bearer | The case for and against the call (strongest input groups each way), the competing call with its model votes, what change to a verifiable input would overturn it, and the lab test that settles it. Every sentence is a fixed template over computed results and lists its evidence IDs. Accepts `known=`. |
| `GET /api/v1/studies/{id}/next-measurements` | Bearer | Decision-support heuristic: the WHO CNS5 adult diffuse-glioma categories still consistent with the settled markers (lab results, or Stable calls with real signal) and the lab tests ranked by how far they would narrow them. MGMT is listed as treatment-relevant only. Also returns, for each possible type, the guideline treatment pathway (EANO 2021 guideline; FDA 2024 vorasidenib label) with how MGMT and grade change it, labelled as a summary for tumor-board discussion, not a recommendation. Accepts `known=`. |
| `POST /api/v1/studies` | Bearer (clinician) | Upload a new study: multipart form with `age` (18-100), `sex` (`M`/`F`) and five NIfTI files `t1`, `t1c`, `t2`, `flair`, `seg` (skull-stripped, co-registered, one voxel grid; `.nii` or `.nii.gz`, 40 MB each; mask labels 1 necrotic core, 2 edema, 4 enhancing). Returns 202; processing runs in an isolated worker process, one upload at a time. The study then works with every analysis route. |
| `GET /api/v1/studies/{id}/status` | Bearer | Processing state of an upload (`processing`, `ready`, `failed` with `error_code`). |
| `DELETE /api/v1/studies/{id}` | Bearer (owner) | Delete one of your own uploads (files and record). |
| `GET /api/v1/studies/{id}/lime?marker=` | Bearer | Explainable AI: LIME (Ribeiro et al., 2016) local explanation of one marker's call. Each evidence group (sequence × tumor region, shape, composition, age, sex) is switched between the patient's values and the cohort median in 400 random patterns; a weighted linear model per set member gives each group's effect, plus the surrogate's local fit (R²), model agreement, and a per-region map (enhancing / necrotic / edema) that the viewer paints onto the tumor. |
| `GET /api/v1/metrics/summary` | none | Public headline numbers for the landing page: held-out AUC per deployed model set (only for the exact deployed model files) and the number of demo cases. |
| `GET /api/v1/model-card` | Bearer | Intended use, data source and cohort counts, limitations, and per deployed model set: size, families, CV loss, skill, verdict thresholds, library versions and held-out test metrics (AUC with 95% CI, error rate per verdict). Metrics are shown only for the exact model file they were computed on. |
| `GET /api/v1/audit/verify` | Bearer (reviewer) | Recomputes the hash-chained audit log; returns whether it is intact, the entry count and the first tampered entry. Every profile, evidence, doubt, tipping, falsification, reveal and volume read is recorded with IDs only. |
| `GET /api/v1/studies/{id}/volumes` | Bearer | MRI sequences stored for the study (`t1`, `t1c`, `t2`, `flair`, `seg`) |
| `GET /api/v1/studies/{id}/volume/{sequence}` | Bearer | One compressed NIfTI volume for the viewer; same access rule as the case itself |

Example with curl:
```bash
curl -c cookies.txt -X POST http://localhost:8080/api/v1/auth/login -H "Content-Type: application/json" -d '{"username":"<name>","password":"<password>"}'
curl http://localhost:8080/api/v1/cases -H "Authorization: Bearer <access_token>"
curl -b cookies.txt -c cookies.txt -X POST http://localhost:8080/api/v1/auth/refresh
# Upload a study (clinician account; files are .nii or .nii.gz). Then poll /status until "ready".
curl -X POST http://localhost:8080/api/v1/studies -H "Authorization: Bearer <access_token>" \
  -F age=41 -F sex=F -F t1=@t1.nii.gz -F t1c=@t1c.nii.gz -F t2=@t2.nii.gz -F flair=@flair.nii.gz -F seg=@seg.nii.gz
curl http://localhost:8080/api/v1/studies/<study_id>/status -H "Authorization: Bearer <access_token>"
```

## Auth design
- Passwords hashed with argon2id.
- Access tokens: HS256 JWT, 15-minute lifetime, sent as `Authorization: Bearer`.
- Refresh tokens: random, stored only as SHA-256 hashes, delivered in an HttpOnly `SameSite=Strict` cookie
  scoped to `/api/v1/auth`, rotated on every use. Replaying an already-used refresh token revokes the whole
  session.
- 5 failed logins lock the account for 15 minutes. Login errors are identical for unknown users and wrong
  passwords.
- Roles: `clinician`, `reviewer`. Every case route goes through one shared access check; cases owned by
  other users are indistinguishable from nonexistent ones (404).

## Error codes
Every error response has the shape `{error_code, message, request_id}`.

| Code | Meaning |
|---|---|
| `VALIDATION_ERROR` | Request failed schema validation (unknown fields, wrong types, out-of-range values) |
| `AUTH_REQUIRED` | No access token supplied |
| `AUTH_INVALID_CREDENTIALS` | Login failed (same response for unknown user, wrong password, locked account) |
| `AUTH_INVALID_TOKEN` | Access or refresh token invalid, expired, revoked or reused |
| `FORBIDDEN` | Authenticated but the role is not allowed |
| `RATE_LIMITED` | Too many sign-in attempts or analysis requests from this client; retry after `Retry-After` seconds |
| `PAYLOAD_TOO_LARGE` | Request body over 1 MB |
| `UPLOAD_TOO_LARGE` | An uploaded file is over 40 MB, or over 160 MB once decompressed |
| `NIFTI_INVALID` | A file is not a valid 3D NIfTI-1 volume (wrong format, dimensions, data type, spacing, truncated) |
| `NIFTI_SHAPE_MISMATCH` | A sequence is not on the tumor mask's voxel grid |
| `MASK_INVALID` | The mask has labels other than 0/1/2/4, or fewer than 100 tumor voxels |
| `NOT_SKULL_STRIPPED` | A volume's outer border is not background: upload brain-extracted volumes only |
| `MISSING_SEQUENCE` | One of the five files is missing |
| `EXTRACTION_FAILED` / `EXTRACTION_TIMEOUT` | Processing failed or took longer than 4 minutes |
| `UPLOAD_LIMIT` | 10 uploads are already kept for this account |
| `LENGTH_REQUIRED` | An upload without a declared size |
| `SERVER_BUSY` | All heavy-computation slots are in use; retry after `Retry-After` seconds |
| `NOT_FOUND` | Resource doesn't exist or isn't visible to this user |
| `INVALID_KNOWN_MARKER` | A `known` value isn't `<IDH\|1p19q\|MGMT\|GRADE>:<0\|1>`, or repeats a marker |
| `FEATURES_NOT_READY` | No extracted imaging features exist for this study yet |
| `NO_GROUND_TRUTH` | No lab results exist for this study (uploads, or no dataset row) |
| `MARKER_ALREADY_KNOWN` | Evidence was requested for a marker given as a known lab result |
| `MODEL_NOT_AVAILABLE` | No model set is deployed for the requested marker |
| `VOLUME_NOT_AVAILABLE` | The study has no stored volume for that sequence |
| `HTTP_ERROR` | Generic HTTP error (404, 405, ...) |
| `INTERNAL_ERROR` | Unexpected server error (details only in server logs) |
