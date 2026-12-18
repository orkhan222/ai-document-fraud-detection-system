# Document Forgery Detection Pipeline

Multi-stage machine learning pipeline that decides whether a scanned or photographed document is authentic, suspicious or forged, and shows where the suspicious regions are. Served through a FastAPI backend with Docker, CI and evaluation tests.

## Pipeline

| Stage | Module | What it does |
|---|---|---|
| 1. Preprocessing and quality check | `preprocessing/` | Format handling, resizing, denoising, image quality score |
| 2. Document detection | `ingestion/` | Bounding box or segmentation, perspective correction and cropping |
| 3. Document type classification | `classification/` | Identifies the document type |
| 4a. Forensics | `forensics/` | ELA, noise maps and CNN-based tampering detection |
| 4b. OCR | `ocr/` | Text extraction plus font and layout consistency checks |
| 4c. Security elements | `signature_stamp/` | Signature, stamp and security-element verification |
| 4d. Metadata | `metadata/` | EXIF and file metadata analysis |
| 5. Fusion / decision model | `fusion/` | Combines all signals into authentic / suspicious / forged with a confidence score |
| 6. Explainability | `explainability/` | Produces a mask of the suspicious regions |

Stage 4 runs its four extractors in parallel. Full configuration lives in `configs/pipeline.yaml`.

## Structure

```text
document-forgery-detection-pipeline/
├── configs/          # data.yaml, model.yaml, pipeline.yaml
├── data/             # raw (immutable) / interim / processed
├── src/doc_auth/
│   ├── ingestion/        # dataset loading, document detection and cropping
│   ├── preprocessing/    # quality check
│   ├── classification/   # document type classification
│   ├── ocr/              # OCR, font and layout checks
│   ├── forensics/        # ELA, noise map, CNN tampering detection
│   ├── signature_stamp/  # signature, stamp, security elements
│   ├── metadata/         # EXIF and metadata analysis
│   ├── fusion/           # decision model
│   ├── explainability/   # suspicious-region masks
│   ├── schemas/          # internal data structures between modules
│   └── utils/            # BaseDocModel, model registry, logging
├── api/              # FastAPI backend: HTTP schemas, services, main.py
├── tests/            # unit, integration, evaluation
├── scripts/          # data preparation, training and helper scripts
├── pyproject.toml
├── Dockerfile
├── Makefile
└── .env.example
```

`src/doc_auth/schemas/` holds internal structures passed between modules (`PipelineContext`, `LabelSchema`), while `api/schemas/` holds the Pydantic HTTP request and response models. The two are kept separate on purpose.

## Setup

```bash
python -m venv .venv && source .venv/bin/activate
make install
cp .env.example .env
```

## Run

```bash
make run          # start the API locally (http://localhost:8000)
make test         # unit and integration tests
make test-eval    # metric-based evaluation tests
make lint
make docker-build && make docker-run
```

## Engineering standards

Python 3.11+, single-responsibility functions and a minimum 70% test coverage target. Every model implements the sklearn-style `BaseDocModel` interface (fit / predict), so modules can be swapped without touching the rest of the pipeline. Training code (`scripts/`, `src/doc_auth/*`) is separated from production inference code (`api/`, `src/doc_auth/inference/`). OCR preprocessing and forensic preprocessing are kept apart, because forensic analysis must preserve the original colour, noise and compression traces.

## Dataset

Train / validation / test split is 70 / 15 / 15, stratified by label, document type, tamper type and source. Labels exist at document level (authentic / forged / suspicious) and region level (mask or bounding box), together with tamper type and difficulty, and every sample is annotated by at least two annotators. Details are in `configs/data.yaml`.

## Model registry

`src/doc_auth/registry/model_registry.py` records which dataset version each model was trained on and the metrics it reached. It is file-based today and can be replaced with MLflow or DVC in production (see `configs/model.yaml`).

## Tech stack

Python, OpenCV, scikit-image, scikit-learn, Tesseract OCR, PyMuPDF, FastAPI, Pydantic, Docker, GitHub Actions CI, pytest, ruff, mypy
