# KissanSevaAI — Crop Disease ML Inference Service

Python **FastAPI** service (`:8000`) providing **V1 DINOv2-S/14 ONNX + FAISS** crop disease retrieval alongside **V3 Calibrated SVM + Hybrid Shadow Mode** telemetry.

---

## Active Architecture (Production V1 + Shadow V3)

- **Feature Backbone:** `dinov2_vits14_cls_mean.onnx` executed via ONNX Runtime (`CPUExecutionProvider`), producing `768`-dim L2-normalized embeddings from concatenated `[CLS]` and mean patch tokens (`256` short-side bilinear resize -> `224x224` center crop, EXIF orientation corrected).
- **Production Head (`ACTIVE_CROP_MODEL=v1`):**
  - FAISS `IndexFlatIP` cosine similarity index over **67 crop-disease classes** (`2,144` reference images).
  - Returns top predicted class, cosine similarity, k-NN neighborhood consensus, top-5 matches, and uncertainty gating (`needs_review`).
- **Shadow Candidate (`ENABLE_V3_SHADOW=true`):**
  - Evaluates repaired V3 candidate (`CalibratedClassifierCV(LinearSVC, C=2.0)` + full FAISS fusion + 6-signal open-set OOD gate) alongside V1 and appends non-blocking comparison telemetry to `logs/shadow_comparison.jsonl`.
  - Instant rollback supported via `ACTIVE_CROP_MODEL` environment flag (`v1` / `v3_svm`).
- **Input Security Guards:** Restricts uploads to `JPEG` / `PNG` / `WebP`, enforces `10 MB` max size (`413`) and `40 MP` pixel cap (`400`) against decompression bombs.

---

## Model Assets Layout

Required files in `ml-service/model_assets/` (configurable via `CROP_MODEL_DIR`):
- `dinov2_vits14_cls_mean.onnx`
- `crop_index.faiss`
- `train_labels.npy`
- `classes.json`
- `model_meta.json`

Optional V3 shadow candidate assets reside under `ml-service/model_candidates/v3_svm_repaired/` (`V3_CANDIDATE_DIR`).

---

## Local Setup & Execution

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Start V1 active + V3 shadow service
ACTIVE_CROP_MODEL=v1 ENABLE_V3_SHADOW=true uvicorn app:app --host 0.0.0.0 --port 8000
```

---

## Endpoints

- `GET /health` — Reports loaded model status, `active_model`, `shadow_mode_enabled`, class count (`67`), and index size (`2144`).
- `POST /api/crop/predict` — Multipart image (`file`) production diagnosis (+ shadow telemetry when enabled).
- `GET /api/crop/v3/health` — Diagnostic readiness of V3 candidate head & assets.
- `POST /api/crop/v3/predict` — Isolated V3 candidate evaluation endpoint with V1 comparison block.
- `GET /api/crop/shadow/stats` — Aggregated V1 vs V3 agreement & latency telemetry.

---

## Testing

```bash
venv/bin/pytest tests/ -v
```
