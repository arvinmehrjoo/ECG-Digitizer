# Evaluation and Experimental Results — ECG Digitizer V1

## 1. Overview

This document presents the experimental evaluation of ECG Digitizer V1, a computer vision-based system designed to reconstruct digital ECG signals from standard 12-lead ECG images.

The evaluation focuses on geometric correction, waveform extraction, signal reconstruction quality, and the reliability of the processing pipeline.

The experiments use synthetic ECG images derived from the PTB-XL dataset, with corresponding digital signals serving as reference data.

## 2. Dataset and Evaluation Setup

The project uses ECG data derived from PTB-XL.

| Parameter | Specification |
|---|---|
| Dataset | PTB-XL |
| Target sampling frequency | 100 Hz |
| ECG configuration | 12 leads |
| Samples per lead | 250 |
| Image layout | 3 × 4 |
| Evaluation image levels | Clean, L1, L2 |
| Main evaluation set | 600 images |
| Total lead-level comparisons | 7,200 |

The evaluation uses synthetic image variations to investigate the system's behavior under different image conditions.

## 3. Evaluation Metrics

The following metrics are used to assess reconstruction quality:

- **Correlation:** Measures similarity between reconstructed and reference waveform shapes.
- **RMSE:** Measures the root mean squared reconstruction error.
- **MAE:** Measures the average absolute reconstruction error.
- **Geometric Error:** Measures deviations in image alignment and correction.
- **Processing Reliability:** Tracks successful processing and extraction failures.

No single metric is sufficient to describe the complete quality of ECG reconstruction.

## 4. Pipeline Reliability

During the reported 600-image evaluation:

| Metric | Result |
|---|---:|
| Evaluated images | 600 |
| Lead-level comparisons | 7,200 |
| Failed comparisons | 0 |

These results indicate that all planned comparisons in this evaluation completed successfully.

Successful processing does not necessarily imply perfect waveform reconstruction.

## 5. Rotation Estimation and Deskewing

Rotation correction was evaluated using the L2 image condition.

| Metric | Result |
|---|---:|
| Mean absolute rotation angle | 0.5079° |
| Maximum absolute rotation angle | 0.9305° |

An additional deskewing experiment on 20 L2 samples showed:

| Metric | Before | After |
|---|---:|---:|
| Mean absolute angle | 0.326° | 0.108° |
| Correlation | 0.9578 | 0.9574 |
| Within-window residual | 0.1059 | 0.0919 |

The results show improved geometric alignment and reduced residual error, while waveform correlation remained nearly unchanged.

## 6. Row Alignment Experiment

An alignment experiment evaluated the effect of row alignment on reconstruction quality under L2 conditions.

| Metric | Before | After |
|---|---:|---:|
| Correlation | 0.5522 | 0.7592 |
| RMSE | 0.1411 | 0.1076 |

The experiment showed an improvement in both waveform similarity and reconstruction error.

The estimated global lag slope was approximately -0.321 samples per pixel.

## 7. Conditional Panel Rectification

Conditional rectification was evaluated on 2,400 panel-level cases.

| Metric | Result |
|---|---:|
| Evaluated panels | 2,400 |
| Rectified panels | 53 |
| Rectification rate | 2.208% |
| Geometry agreement | 99.958% |

All 53 rectification cases occurred in Lead III.

### Holdout Comparison

| Metric | Axis-based | Rectified |
|---|---:|---:|
| Correlation | 0.789166 | 0.793554 |
| RMSE | 0.118636 | 0.093722 |

The holdout results indicate improved reconstruction metrics in the evaluated rectified cases.

The relatively low rectification rate also shows that the system applies geometric correction selectively rather than transforming every panel.

## 8. Clean Image Baseline Test

A baseline smoke test was performed using ECG record 170 under clean image conditions.

| Metric | Result |
|---|---:|
| Correlation | 0.942626 |
| RMSE | 0.049117 |
| MAE | 0.020462 |
| Rectification rate | 0% |

This test provides a reference point for reconstruction performance under clean image conditions.

## 9. Experimental Interpretation

The reported experiments provide evidence that:

- The processing pipeline completed all planned comparisons in the 600-image evaluation.
- Deskewing improved geometric alignment.
- Row alignment improved correlation and reduced reconstruction error in the evaluated L2 experiment.
- Conditional rectification produced improvements in the reported holdout comparison.
- Clean-image reconstruction achieved high waveform correlation in the baseline test.

These findings are specific to the reported experimental configurations and should not be interpreted as universal performance guarantees.

## 10. Future Development and Research Directions

The long-term vision of ECG Digitizer V1 is to evolve from an ECG image-to-signal reconstruction system into a more comprehensive AI-assisted ECG analysis and educational platform.

### 10.1 Improving AI-Based Cardiac Pattern Recognition

A major development direction is integrating advanced deep learning models to improve the accuracy of ECG analysis and the identification of potentially abnormal cardiac patterns.

Future work will focus on:

- Training and fine-tuning deep learning models for ECG classification.
- Improving the recognition of different cardiac abnormalities and disease-associated patterns.
- Expanding the range of detectable ECG patterns.
- Evaluating model performance using appropriate datasets and clinically relevant metrics.
- Combining reconstructed digital signals with image-based information when beneficial.

### 10.2 Synthetic ECG Signal and Image Generation for Medical Education

Another planned feature is an educational ECG generation environment designed for medical students, researchers, and educators.

The proposed system aims to generate synthetic ECG signals and corresponding ECG images representing different cardiac conditions and waveform patterns.

Potential capabilities include:

- Generating normal and abnormal ECG examples.
- Creating synthetic signals associated with selected cardiac conditions.
- Converting generated signals into realistic 12-lead ECG images.
- Providing adjustable waveform parameters for educational demonstrations.
- Supporting interactive learning and comparison of different ECG patterns.

The goal is to provide students with a broader collection of ECG examples for studying waveform characteristics and understanding cardiac abnormalities.

### 10.3 LLM-Powered ECG Analysis and Structured Reporting

Large Language Models (LLMs) may be integrated into the analysis pipeline to provide more detailed interpretations of model outputs and generate structured ECG reports.

The proposed architecture may combine numerical ECG analysis, deep learning predictions, and language model reasoning.

Potential capabilities include:

- Generating detailed explanations of detected ECG patterns.
- Summarizing potential abnormalities across multiple leads.
- Producing structured reports describing suspected cardiac conditions.
- Explaining the relationship between waveform characteristics and model predictions.
- Presenting analysis results in a more understandable format for educational and research purposes.

LLMs would operate as an additional analysis and reporting layer, supported by ECG signal measurements and validated model outputs rather than serving as an independent diagnostic authority.

## 11. Conclusion

The experimental results demonstrate the feasibility of reconstructing structured 12-lead ECG signals from synthetic ECG images using a computer vision-based processing pipeline.

The combination of deskewing, conditional geometric correction, baseline estimation, and Dynamic Programming-based waveform extraction provides a foundation for further research in ECG digitization.

Beyond signal reconstruction, the long-term development vision includes AI-assisted cardiac pattern recognition, synthetic ECG generation for medical education, and LLM-powered analytical reporting.

**Developed by Arvin Mehrjoo**
