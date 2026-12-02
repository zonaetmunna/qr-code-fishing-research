# QR Code Phishing Detector ("Quishing" Detector)

Scan a QR code and find out if the link inside is safe, risky or dangerous, with the reasons why.

B.Sc. thesis (team project), World University of Bangladesh:
*An Explainable QR Code Analysis for Detecting Phishing and Malicious URLs Using Machine Learning*

**Live API:** <https://zonaet-qrcode-fishing.hf.space> ([interactive docs](https://zonaet-qrcode-fishing.hf.space/docs))

| Web | Mobile |
|---|---|
| ![Web app flagging a dangerous link](research/figures/wb-danger.png) | ![Mobile app flagging a dangerous link](research/figures/mobile-danger.png) |

## What it does

- **Three ways to scan** on web and mobile: upload a QR image, use the camera, or paste a URL.
- **Decodes any QR payload** (URL, Wi-Fi, phone, email, SMS, geo, text) with pyzbar and an OpenCV fallback. Wi-Fi passwords are redacted before storage.
- **Classifies URLs with a trained model** into 4 classes: benign, phishing, malware, defacement. The API maps this to SAFE / RISKY / DANGEROUS with a confidence score.
- **Explains the verdict** with readable indicators (raw IP host, punycode, URL shortener, deep subdomains, suspicious TLD or path keywords, look-alike brand names).
- **Stores scan history** in PostgreSQL (SQLite also works locally).

## Architecture

```
 Web (Next.js) / Mobile (Expo)
   │  upload image · camera · paste URL
   ▼
 FastAPI  ── POST /api/v1/scan      (QR image)
          └─ POST /api/v1/scan-url  (URL / text)
   │
   ├─ 1. QR decoder (pyzbar → OpenCV fallback) → payload text
   ├─ 2. Payload type detection (url / wifi / phone / ...)
   ├─ 3. For http(s) links:
   │      URL model (char sequence + brand-similarity features) → class + confidence
   │      URL heuristics → human-readable indicators
   ├─ 4. Save scan (SQLAlchemy → PostgreSQL / Neon)
   ▼
 JSON: classification, confidence, threat_type, indicators
```

Deployment: backend as a Docker app on Hugging Face Spaces, database on Neon, web on Vercel, mobile via Expo / EAS.

## Tech stack

| Layer | Technology |
|---|---|
| ML / training | TensorFlow / Keras, scikit-learn, pandas, Google Colab |
| Backend | Python 3.11, FastAPI, SQLAlchemy, Pydantic Settings, pyzbar, OpenCV |
| Database | PostgreSQL (Neon), SQLite for local dev |
| Web | Next.js 16, React 19, Tailwind CSS, shadcn/ui-style components, Vitest |
| Mobile | Expo 56, React Native, Expo Router, expo-camera, NativeWind |
| Deploy | Docker, Hugging Face Spaces, Vercel, Expo EAS |

## Model approach and results

- **Classify the URL, not the image.** A QR code is a lossless encoding of its text, so the pixels carry no phishing signal. The system decodes the QR first and models the URL string.
- **Dual-input model:** (1) a character-level tower (Embedding → Conv1D → multi-head self-attention → pooling) over the normalized URL, and (2) four brand-similarity features (exact brand/subdomain match, edit distance to nearest brand, near-miss, homoglyph match like `paypa1`).
- **Data:** about 402,684 URLs from a labelled malicious-URL dataset, live feeds (OpenPhish, URLhaus), top global sites and university sites, plus synthetic look-alike brand URLs and hard benign examples.
- **Training/serving parity:** URL normalization and feature code in `ml_service.py` match the notebook exactly. The tokenizer JSON carries the character map, class order and brand list.

Reported results (from `docs/HOW_IT_WORKS.md` and the thesis presentation script):

| Metric | Value |
|---|---|
| 4-class accuracy | 91.2% |
| Safe vs. threat accuracy | 93% |
| Safe vs. threat ROC-AUC | 0.97 |
| Inference time | about 62 ms per URL |

**Ablation:** a character-only model reached almost the same accuracy. The synthetic training examples drive accuracy; the brand features mainly make the verdict explainable ("one letter off paypal").

## Project structure

```
qr-code-fishing-backend/    FastAPI app: api/routers, services (decoder, ML, heuristics), db, tests
qr-code-fishing-frontend/   Next.js web app
qr-code-fishing-mobile/     Expo / React Native app
research/notebook/          Colab notebooks (qr_phishing_url_training.ipynb = current model)
research/figures/           Architecture diagrams and app screenshots
docs/                       HOW_IT_WORKS.md and study guides
test/                       Sample safe / phishing QR images for demos
deploy-backend.ps1          Pushes the backend to the Hugging Face Space
```

## Getting started

**Prerequisites:** Python 3.11+, the system `zbar` library (`libzbar0` on Debian/Ubuntu), Node.js with pnpm (web) and npm (mobile).

### Backend

```bash
cd qr-code-fishing-backend
pip install -r requirements.txt
cp .env.example .env        # then set DATABASE_URL, CORS_ORIGINS, MAX_UPLOAD_BYTES
uvicorn app.main:app --host 0.0.0.0 --port 8000
pytest                      # run tests
```

The trained model file is not committed (`*.keras` is git-ignored). Export `phishing_url_model.keras` from the training notebook and place it next to `app/models/ml/url_tokenizer.json`. Without it, the API still runs with heuristics only.

### Web

```bash
cd qr-code-fishing-frontend
pnpm install
cp .env.example .env        # NEXT_PUBLIC_API_URL=http://localhost:8000
pnpm dev                    # http://localhost:3000
```

### Mobile

```bash
cd qr-code-fishing-mobile
npm install
cp .env.example .env        # EXPO_PUBLIC_API_URL (use your LAN IP or the live API on a phone)
npx expo start -c
```

| Where | Variable | Purpose |
|---|---|---|
| Backend | `DATABASE_URL` | SQLAlchemy database URL |
| Backend | `CORS_ORIGINS` | Comma-separated allowed origins |
| Backend | `MAX_UPLOAD_BYTES` | Max image size (default 5 MB) |
| Web | `NEXT_PUBLIC_API_URL` | Backend base URL |
| Mobile | `EXPO_PUBLIC_API_URL` | Backend base URL |

Deployment steps (Hugging Face Spaces, Neon, Vercel, EAS) are in [`qr-code-fishing-backend/DEPLOY.md`](qr-code-fishing-backend/DEPLOY.md) and [`DEVELOPMENT.md`](DEVELOPMENT.md).

## API overview

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/v1/health` | Liveness check |
| GET | `/api/v1/health/ready` | Readiness (checks the database) |
| POST | `/api/v1/scan` | Analyze a QR image (multipart `file`) |
| POST | `/api/v1/scan-url` | Analyze a URL or text (`{"url": "..."}`) |
| GET | `/docs` | Swagger UI |

## Team

B.Sc. thesis (team project), Dept. of CSE, World University of Bangladesh, June 2026.
Team: Md Shahidul Islam, Md Riad Khan, Md Zonaet Hossain Munna. Supervisor: Mst. Nishita Aktar, Lecturer.

Built by Md. Zonaet Hossain Munna — [LinkedIn](https://www.linkedin.com/in/md-zonaet-hossain-munna-22b909216/)
