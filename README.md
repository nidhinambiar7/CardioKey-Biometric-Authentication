# CardioKey

**A low-cost ECG–PPG system for identity verification and exploratory wellness monitoring.**

CardioKey is a research prototype. A handheld ESP32 unit records single-lead ECG and fingertip PPG, uploads the recording to the cloud, and a Python worker verifies the person's identity from their ECG using a 1D residual convolutional encoder. An Android app manages users, starts scans and shows the result.

> Research prototype. Wellness outputs are exploratory estimates, **not** medical diagnoses. The authentication threshold (0.366) was set on a small development set and is not independently validated.

## Team

B.E. Computer Science and Engineering project (Major Project Phase 2, 2025–2026), B.M.S. College of Engineering, Bengaluru.

- Michelle Karikkassery
- Nidhi Pramod Nambiar
- Pooja C Hadli
- Nandana Kishore C Nair

**Guide:** Dr. K. Panimozhi, Associate Professor, Department of CSE, BMSCE

## How it works

```
 ESP32 unit                Flask API (EC2)              S3 + Supabase            ML worker (EC2)
 AD8232 ECG   ──record──►  creates session,   ──────►   raw CSV + session  ──►   quality checks,
 MAX30102 PPG  presigned   issues presigned URL         rows                     1D ResNet embedding,
 OLED status   S3 upload                                                         cosine match, health
                                                                                 estimates
                                  ▲                                                   │
                                  └──────── Android app polls session status ◄────────┘
                                            (verdict + wellness tiles)
```

1. In the Android app, an admin enrolls a person (5-minute recording) or starts a verification scan (15 seconds).
2. The Flask API creates a session and gives the ESP32 a time-limited presigned S3 URL.
3. The ESP32 records ECG and PPG with timestamps and uploads the CSV straight to S3.
4. The worker polls S3, resamples the ECG to 100 Hz, screens window quality, and computes a 64-dimensional embedding.
5. For enrollment, embeddings are averaged into a template. For verification, the probe is matched to enrolled templates by cosine similarity.
6. The verdict and wellness estimates are written to S3 and Supabase, and the app displays them.

## Repository structure

```
Android-App/      Android client (Kotlin, Jetpack Compose) – see note below
Backend/          Flask API (app.py)
ML-Workers/       Inference worker and ML pipeline
  cardiokey_worker.py   polls S3, runs enrollment/authentication
  cardiokey_ml.py       preprocessing, encoder, matching, health estimates
  requirements.txt
ESP32-Firmware/   CardioKey.ino (acquisition, Wi-Fi setup, upload)
Casing/           3D-printed enclosure files
CardioKey PCB Design.pdf
.env.example
```

## Hardware

| Part | Role |
|---|---|
| ESP32-WROOM-32 | Controller, Wi-Fi, ADC |
| AD8232 | Single-lead ECG front-end (output on GPIO 34, leads-off on GPIO 32/35) |
| MAX30102 | Red/IR PPG sensor over I2C |
| SSD1306 0.96" OLED | Status display |
| TP4056 + Li-ion cell | USB-C charging and power |
| Custom 2-layer PCB, 3D-printed enclosure | See `CardioKey PCB Design.pdf` and `Casing/` |

## Setup

### 1. Environment variables

Copy `.env.example` to `.env` and fill in your own values. **Never commit `.env`.**

| Variable | Purpose |
|---|---|
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | Optional if the machine has an IAM role |
| `AWS_REGION` | e.g. `ap-south-1` |
| `S3_BUCKET` | Bucket for raw recordings and results |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | Supabase project (server-side only) |
| `PORT` | Flask port (default 5000) |
| `WORKER_POLL_SECONDS` | Worker poll interval (default 3) |

### 2. Backend

```bash
cd Backend
python -m venv venv && source venv/bin/activate
pip install -r ../ML-Workers/requirements.txt
python app.py
```

Main endpoints (see `Backend/app.py` for the full list):

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Health check |
| POST | `/api/v1/users/create` | Register a participant |
| GET | `/api/v1/users/list` | List participants |
| POST | `/api/v1/sessions/enroll/start` | Start an enrollment session |
| POST | `/api/v1/sessions/auth/start` | Start a verification session |
| GET | `/api/v1/sessions/presign-upload` | Presigned S3 upload URL for the device |
| GET | `/api/v1/sessions/<session_id>/status` | Poll session result |
| POST | `/api/v1/sessions/verify-ground-truth` | Record ground truth for evaluation |
| GET | `/api/v1/admin/stats` | Admin statistics |

### 3. ML worker

The worker needs a trained model package, which is **not included in this repository**. Place it at `$CARDIOKEY_MODEL_DIR` (default `/opt/cardiokey/models/CardioKey_Final_Model_Package`), containing the encoder (`cardiokey_final_encoder.keras`), the template file (`enrollment_templates.npz`) and the model/threshold JSON files.

```bash
cd ML-Workers
pip install -r requirements.txt
python cardiokey_worker.py
```

### 4. ESP32 firmware

1. Install the Arduino IDE and the ESP32 board package.
2. Install the libraries used in `CardioKey.ino`: Adafruit GFX, Adafruit SSD1306, SparkFun MAX3010x, ArduinoJson.
3. Select your ESP32 board and port, then compile and upload.
4. On first boot the device starts a Wi-Fi setup access point; the Android app sends the Wi-Fi credentials to the device at `192.168.4.1`.

### 5. Android app

Open the project in Android Studio, let Gradle sync, set your backend URL, then build and run.

## Data and privacy

This repository contains **no participant or patient recordings**, credentials or trained model files.

## Results

Data: 15 participants at BMSCE, recorded over three days (5-minute enrollment plus ~15 s authentication clips; Day 2 and Day 3 include a post-exercise session). The model and threshold were chosen on the Day 1/Day 2 development data, so **all numbers are provisional** and no independent test set was held out.

| Model (development data, 205 probe windows) | Macro Top-1 | EER | ROC-AUC |
|---|---|---|---|
| **ECG only, public-pretrained (selected)** | **75.5%** | **10.7%** | **0.957** |
| Fused ECG + PPG, public-pretrained | 70.6% | 14.7% | 0.923 |
| PPG only (best of the PPG candidates) | 20.7% | 39.5% | 0.629 |

- Identity is decided from **ECG only**. Adding the low-cost fingertip PPG did not improve results, so PPG is used for signal quality and wellness estimates.
- Cross-day drift matters more than exercise: on Day 3 the ECG EER rose to about 19.5%, while a one-minute brisk walk raised it by only about 3 percentage points.
- Using about three windows per decision raised recording-level Rank-1 from 63.8% to 76.5%.
- Open-set rejection of people not in the gallery is weak (about 22% of windows rejected), so the prototype is not ready as a stand-alone authenticator.
- Hardware cost: about INR 1,237 for components plus a one-off PCB fabrication cost of INR 8,260, and about INR 500 for disposable electrodes.
- A 124-response perception survey (77.4% interested in heartbeat-based unlocking) and a one-week feasibility case study with two hospitalised cardiology patients were also carried out.

See the project report for the full methodology and tables.

## Limitations

- Evaluated on a small cohort (15 participants); results should not be generalised.
- ECG verification is sensitive to electrode placement across days.
- PPG from a low-cost fingertip sensor was not reliable for identity, so identity relies on ECG.
- Wellness estimates (heart rate, HRV, PPG pulse rate, exploratory respiratory rate and an RR-irregularity flag) are exploratory, uncalibrated and **not** a medical diagnosis. The irregularity flag is not an atrial-fibrillation detector. SpO2 is not computed.
- Spoofing/presentation attacks, latency and battery life were not tested.
