# Methodology — ECG Digitizer V1

## 1. Overview

ECG Digitizer V1 uses a computer vision-based pipeline to reconstruct digital ECG signals from standard 12-lead ECG images.

The methodology combines image preprocessing, geometric correction, baseline estimation, continuity-aware waveform tracking, and pixel-to-signal conversion.

The objective is to recover structured digital signals while preserving waveform morphology and identifying uncertain extraction results.

## 2. Image Preprocessing

The input ECG image is prepared for waveform extraction.

This stage focuses on improving waveform visibility and reducing the impact of image artifacts, background patterns, and unwanted visual elements.

## 3. Rotation Estimation and Deskewing

ECG images may contain small rotational distortions.

The system estimates the image rotation angle and applies deskewing when necessary to improve alignment between the image geometry and the expected ECG layout.

## 4. Conditional Panel Rectification

Each ECG panel is evaluated for potential geometric distortion.

Instead of applying geometric correction to every panel, the system uses a conditional rectification strategy.

Correction is applied only when the detected geometry indicates that it may improve waveform extraction.

This helps avoid unnecessary transformations that could introduce additional signal distortion.

## 5. Baseline Extraction

The baseline represents the vertical reference used to interpret waveform displacement.

The system estimates the baseline of each panel and uses it as a reference for converting the extracted waveform position into signal amplitude.

## 6. Dynamic Programming-Based Waveform Extraction

The central waveform extraction stage uses Dynamic Programming (DP).

Multiple candidate pixels are considered as possible waveform locations. The algorithm evaluates candidate paths while accounting for both local pixel characteristics and continuity between consecutive positions.

The optimization process aims to identify a coherent waveform path rather than independently selecting dark pixels.

This approach helps reduce abrupt jumps and improves the consistency of the extracted signal trajectory.

## 7. Pixel-to-Signal Conversion

After waveform extraction, the pixel coordinates are converted into signal amplitudes using the panel geometry and calibration scale.

The conversion is based on the vertical displacement of the extracted waveform relative to the estimated baseline.

The reconstructed values are organized into digital signal arrays.

## 8. Signal Reconstruction

The system reconstructs the ECG data into a structured 12-lead representation.

Target output specifications:

| Parameter | Value |
|---|---|
| ECG configuration | 12-lead |
| Sampling frequency | 100 Hz |
| Samples per lead | 250 |
| Output dimensions | `(12, 250)` |

## 9. Quality Assessment

The reconstructed signals are evaluated against reference signals during offline validation.

The evaluation includes:

- **Correlation:** Measures similarity in waveform shape.
- **Root Mean Squared Error (RMSE):** Measures the magnitude of reconstruction error.
- **Mean Absolute Error (MAE):** Measures the average absolute deviation.

These metrics provide complementary information about reconstruction quality.

## 10. Uncertainty Handling

Not every ECG image provides sufficient visual information for reliable reconstruction.

When extraction quality is uncertain, the system can mark the corresponding output as:

`needs_review`

This mechanism helps prevent uncertain results from being treated as reliable reconstructions.

## 11. Validation Strategy

The methodology is evaluated using synthetic ECG images derived from the PTB-XL dataset.

The validation process compares reconstructed signals with their corresponding digital reference signals.

Evaluation is performed at multiple levels, including individual leads and complete ECG records.

The current validation results are research-oriented and should not be interpreted as evidence of clinical diagnostic performance.

## 12. Scope and Limitations

ECG Digitizer V1 focuses on image-to-signal reconstruction.

It does not independently establish a clinical diagnosis. However, the reconstructed digital signals can serve as input for future AI-based ECG analysis systems designed to identify potentially abnormal cardiac patterns.

The system is intended for research and engineering evaluation, not clinical decision-making.

---

**Developed by Arvin Mehrjoo**
