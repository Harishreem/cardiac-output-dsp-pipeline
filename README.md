# Clinical AI: Cardiac Output DSP Pipeline

A production-grade Digital Signal Processing (DSP) and Machine Learning pipeline engineered to convert raw Doppler audio signals into clinical Cardiac Output (CO) measurements. This project was developed during the Fallouh Healthcare Clinical AI Hackathon at the University of Birmingham.

## 🚀 Performance & Key Results
* **High Precision:** Achieved a **7.1% Mean Absolute Error (MAE)** in CO readings, significantly outperforming current non-invasive market solutions.
* **Smart Tracking:** Automated real-time heart rate detection using advanced peak-finding algorithms.

## 🛠️ Features & Architecture
* **4-Layer Denoising Pipeline:** Built a robust signal processing architecture using `scipy.signal` to clean raw Doppler audio and isolate cardiac cycles.
* **Predictive Modeling:** Implemented a real-time `LightGBM` regression model to accurately calculate final Cardiac Output values from processed audio features.
* **Automated Peak Detection:** Utilized `scipy.signal.find_peaks` for dynamic, real-time heart rate tracking.

## 🧰 Tech Stack
* **Language:** Python
* **Signal Processing:** SciPy, NumPy
* **Machine Learning:** LightGBM, Scikit-Learn
