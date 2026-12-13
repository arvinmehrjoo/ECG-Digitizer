# System Architecture
## ECG Digitizer V1

The ECG Digitizer V1 system is designed as a multi-stage computer vision pipeline that converts image-based electrocardiograms into structured digital signals.

### 1. Input Image
The system receives a standard 12-lead ECG image as its input.

### 2. Image Preprocessing
Initial image processing prepares the input for reliable waveform extraction and reduces the impact of unwanted visual variations.

### 3. Rotation Estimation and Deskewing
The system estimates image rotation and corrects angular misalignment to improve the geometric consistency of ECG panels.

### 4. Conditional Panel Rectification
Geometric correction is selectively applied when panel alignment indicates that rectification may improve the extraction process.

### 5. Baseline Extraction
The baseline of each ECG panel is estimated to establish the reference position required for converting pixel coordinates into signal amplitudes.

### 6. Dynamic Programming-Based Waveform Extraction
A Dynamic Programming approach tracks the ECG waveform through image pixels while considering continuity and candidate-path costs.

### 7. Pixel-to-Signal Conversion
The extracted waveform coordinates are converted into digital signal values using the image's geometric calibration parameters.

### 8. Signal Reconstruction
The final output is a structured 12-lead ECG signal with 250 samples per lead.

**Output Shape:** `(12, 250)`

### 9. Quality Assessment and Uncertainty Handling
Reconstructed signals are evaluated using correlation, RMSE, and MAE metrics. Uncertain outputs are flagged for further review.

---

## Architecture Summary

```text
ECG Image
    |
    v
Image Preprocessing
    |
    v
Rotation Estimation
    |
    v
Deskewing
    |
    v
Conditional Rectification
    |
    v
Baseline Extraction
    |
    v
Dynamic Programming
Waveform Extraction
    |
    v
Pixel-to-Signal Conversion
    |
    v
12-Lead Signal Reconstruction
    |
    v
Quality Assessment
    |
    v
Final Output: (12, 250)
```

## Design Principles

- Modular image-processing pipeline
- Geometry-aware waveform extraction
- Continuity-aware Dynamic Programming
- Quantitative signal evaluation
- Explicit uncertainty handling
- Reproducible validation workflow

## Future Extension

The reconstructed signals can be integrated with downstream deep learning models for automated ECG pattern recognition and AI-assisted cardiac analysis.
