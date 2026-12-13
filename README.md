# ECG Digitizer V1
![ECG Digitizer AI Cardiac Analysis](./ecg-digitizer-ai-analysis.png)


An independent research and engineering project focused on transforming standard 12-lead electrocardiogram (ECG) images into structured digital signals using computer vision and advanced image processing techniques.

The project aims to bridge the gap between image-based ECG recordings and AI-powered cardiac analysis, enabling reconstructed ECG signals to be used in downstream machine learning and deep learning systems for identifying potentially abnormal cardiac patterns.

## Key Features

- **12-Lead ECG Reconstruction:** Extracting digital waveforms from standard ECG images.
- **Image Processing:** Image deskewing, panel correction, and baseline extraction.
- **Waveform Extraction:** Dynamic Programming-based waveform tracking.
- **Signal Reconstruction:** Converting pixel coordinates into digital ECG signal values.
- **Quality Assessment:** Evaluating reconstructed signals using correlation, RMSE, and MAE.
- **Uncertainty Handling:** Flagging unreliable outputs for manual review.
- **AI-Assisted Cardiac Analysis:** Providing a reconstructed signal representation suitable for downstream models that may identify patterns associated with potential cardiac conditions.

## Technical Specifications

| Component | Specification |
|---|---|
| Dataset | PTB-XL |
| Sampling Rate | 100 Hz |
| ECG Leads | 12 |
| Samples per Lead | 250 |
| Output Shape | `(12, 250)` |
| Extraction Method | Computer Vision + Dynamic Programming |
| Geometric Correction | Deskewing + Conditional Rectification |

## Research and Evaluation

The extraction pipeline has been evaluated using synthetic ECG images derived from PTB-XL.

The evaluation includes:
- Signal correlation
- Root Mean Square Error (RMSE)
- Mean Absolute Error (MAE)
- Lead-level and ECG-level analysis
- Comparison of extraction methods

## Project Architecture

The system follows a multi-stage pipeline:

1. ECG Image Input
2. Image Preprocessing
3. Rotation Estimation and Deskewing
4. ECG Panel Rectification
5. Baseline Extraction
6. Waveform Tracking
7. Pixel-to-Signal Conversion
8. Signal Quality Evaluation

## Future Research Direction

The reconstructed signals can serve as input for deep learning models focused on ECG pattern recognition and AI-assisted identification of potential cardiac abnormalities.

## Developer

**Arvin Mehrjoo**

Computer Vision | Deep Learning | Biomedical Engineering

GitHub: [arvinmehrjoo](https://github.com/arvinmehrjoo)

## Disclaimer

This project is intended for research and engineering purposes. It is not a clinically validated diagnostic device and does not replace professional medical interpretation.
---

## Experimental Platform Demo

Explore the visual previews of the experimental ECG Digitizer web platform.

[View Platform Demo Gallery](./assets/website-concept/README.md)
