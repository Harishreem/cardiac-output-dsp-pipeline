# Peripheral Doppler Cardiac Telemetry System

A non-invasive cardiac output (CO) monitoring system that replaces expensive Medistim flow meters with a commodity Doppler probe, ADC, and a Python DSP + ML stack. Validated on 7 pig cardiac recordings during live pharmacological trials (baseline, Esmolol, Dobutamine).

---

## Architecture Overview

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Web Browser (Single-Page UI)                    │
│      Chart.js (4 panels) │ Spectrogram │ Clinical Report │ PDF Export  │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │ POST /analyze (multipart WAV)
                                   ▼
┌────────────────────────────────────────────────────────────────────────┐
│                        FastAPI Server (app.py)                         │
│                                                                        │
│  ① Audio slice ──► ② Wavelet denoise (db4) ──► ③ Bandpass SOS (1.5-10kHz)
│  ④ Kasai FD estimator ──► ⑤ Velocity conversion ──► ⑥ CO scaling      │
│  ⑦ Envelope filter (15 Hz) ──► ⑧ STFT Spectrogram (Turbo cmap)          │
│                                                                        │
│  ┌───────────────────────────────┐   ┌──────────────────────────────┐  │
│  │ IsolationForest (1.2 MB)      │   │ RandomForestClassifier (32MB)│  │
│  │ hypovolemia_model.pkl         │   │ drug_condition_model.pkl     │  │
│  │ (Unsupervised Anomaly Det.)   │   │ (Google Drive Link)          │  │
│  └───────────────────────────────┘   └──────────────────────────────┘  │
│                                                                        │
│  ⑨ HR / HRV peak detection ──► ⑩ JSON response & report assembly        │
└────────────────────────────────────────────────────────────────────────┘

```

> **Model Storage Note:** Models are loaded into `app.state` at server startup. Due to size constraints, `drug_condition_model.pkl` is hosted on **Google Drive** (https://drive.google.com/file/d/1edmKlodw38g1WFGDfS1JaY3lfdtE2Aca/view?usp=drive_link) and downloaded into the root directory before running.

---

## Core Components & File Structure

Shared foundation: `constants.py` and `dsp_utils.py` supply parameters and logic to all scripts without code duplication.

```
Pulse-Doppler-Signal-Processing/
├── app.py                     # FastAPI web server & /analyze endpoint
├── constants.py               # Single source of truth for DSP/ML parameters
├── dsp_utils.py               # Signal processing utilities & extract_co()
├── drug_labels.py             # Ground-truth registry for pig WAV recordings
├── train_model.py             # LOFO cross-validation & model training
├── verify_model.py            # Automated per-file verification suite
├── test_integration.py        # API end-to-end integration test
│
├── drug_condition_model.pkl   # RandomForest classifier (~32 MB, Google Drive)
├── hypovolemia_model.pkl      # IsolationForest anomaly detector (~1.2 MB)
│
├── static/                    # Frontend SPA (HTML/JS/CSS glassmorphism)
├── scripts/                   # Medistim calibration & filter comparison utilities
└── data/                      # 7 raw pig Doppler WAV recordings (git-ignored)

```



## DSP Pipeline Summary

1. **Signal Format:** Stereo 96 kHz WAV (`Ch 1 = I`, `Ch 2 = Q`). Complex signal z = I + jQ.
2. **Wavelet Denoising:** 3-level Daubechies-4 (`db4`) with soft thresholding (0.5\sigma).
3. **Bandpass Filtering:** 4th-order Butterworth SOS (1,500Hz - 10,000Hz).
4. **Kasai Autocorrelation:** Lag-1 cross-correlation (N=256, hop=128) to compute instantaneous Doppler shift (fd).
5. **Velocity & CO Conversion:**
   v = (fd * c) / (2 * f_tx * cos(theta)) where c = 1540 m/s, f_tx = 8 MHz, theta = 30 degrees.
   CO (L/min) = v * A * 6.0 where A = 4.0 cm^2.
7. **Envelope & Spectrogram:** 3rd-order Butterworth lowpass ($15\text{ Hz}$) + 1024-point STFT.


## Machine Learning Models

### 1. IsolationForest (`hypovolemia_model.pkl`)

Task: Unsupervised anomaly detection (n_estimators=100, contamination=0.15).

Features: [mean, std, min, max, ptp] extracted per rolling window.

Logic: Flags Hypovolemia (low mean), Arrhythmia (high PTP), Hyperdynamic states (high mean), or Heart Failure (low std). Files with greater than 15% anomalous windows are flagged.

### 2. RandomForestClassifier (`drug_condition_model.pkl`)

Task: 4-class drug state classification (n_estimators=200, max_depth=15).

Source: Download from Google Drive https://drive.google.com/file/d/1edmKlodw38g1WFGDfS1JaY3lfdtE2Aca/view?usp=drive_link into the root directory.

Classes: Baseline, Esmolol_HRSlow, Esmolol_Arrhythmia, Dobutamine_HighCO.

Inference: Soft majority vote averaging probability vectors across rolling windows.


## Verification & Metrics

Leave-One-File-Out (LOFO) Validation: 7/7 (100%) accuracy on held-out file evaluation.

Anomaly Detection Performance: Correctly isolates baseline (8% to 12% anomaly) vs. pharmacological intervention (19% to 32% anomaly).

CO Calibration: R^2 = 0.87 linear correlation against reference Medistim measurements.

HR Estimation: +/- 1.8% error relative to ground truth (114 BPM to 112 BPM).

## Quickstart

# Clone & set up environment
git clone https://github.com/Harishreem/cardiac-output-dsp-pipeline.git
cd cardiac-output-dsp-pipeline
python -m venv .venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Download drug_condition_model.pkl from Google Drive into the root folder

# Run server (http://localhost:8000)
python app.py

# Optional: Run test & verification suites
python verify_model.py
python test_integration.py

