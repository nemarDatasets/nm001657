[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001657-blue)](https://doi.org/10.82901/nemar.nm001657)

Derivative continuous EEG with recorded EOG and EMG channels from all 32 participants in the physiotherapist-assisted wrist-movement cohort; 128 BrainVision recordings. Acceleration recordings are omitted.

# Physiotherapist-Assisted Wrist Movement Protocol for EEG-Based Corticokinematic Coherence Assessment

Source: Physiotherapist-Assisted Wrist Movement Protocol for EEG-Based Corticokinematic Coherence Assessment
Pinned release: https://doi.org/10.6084/m9.figshare.29589566.v1
Creators, in registry order: Fanni Kovács, Adél Ernhaft, Gábor Fazekas, János Horváth.
License: CC-BY-4.0; see LICENSE.
Paper: https://doi.org/10.1038/s41598-025-17330-5

Scope
All 32 participant archives were unpacked. All 128 .hed/.flo recording pairs were converted, with one participant per source participant code. Each participant contributes left and right hand movement with two blocks per hand, all in source session t1. No EEG recording pair was omitted. The study also administered a force-exertion task, but this source release covers hand movement only; no force-exertion recordings are claimed here.

All 128 extensionless movement files (the same basename as their paired .hed/.flo recording), participant_info.txt, and all 32 .7z containers are omitted. Source headers and binary containers are replaced by BrainVision headers and signal files. The native acceleration timestamps and trigger bytes have not been mapped to EEG sample time, so no unsupported movement events or acceleration signals are included. The raw source remains available at the pinned release. No documents, images, demographic tables, archives, voice audio, or inferred identity mappings are included.

Labels and channels
Task wristmovement is physiotherapist-assisted passive wrist movement. Acquisition bal and jobb retain the source Hungarian labels for left and right hand. Session t1 and run 01/02 retain the source session and block numbering. Channel names and column order are preserved from each .hed header. 12 recordings with 67 channels (63 EEG, 2 EOG, 2 EMG); 116 recordings with 68 channels (61 EEG, 3 EOG, 4 EMG). HEOGL, HEOGR, HEOG and VEOGL are EOG; FCR-r, ECRL-r, FCR-l, ECRL-l, FCR and ECRl are EMG. Unsided FCR/ECRl labels retain their source spelling without inferring laterality. All remaining recorded columns are EEG. The paper describes 61 EEG electrodes with O1 and O2 added for the first three participants; per-file channel counts here follow the deposited headers, not a fixed nominal amplifier count. No coordinates were inferred.

Signal representation
The paper specifies 2000 Hz acquisition and a 500 Hz online lowpass filter, with reference at the tip of the nose. Deposited header rates and counts: {2000: 128}. The record-page example says 1000 Hz, but each file was converted at its own actual header rate. Numeric float32 samples are preserved exactly, transposed from documented source channel-major layout into BrainVision multiplexed layout. No additional filtering, resampling or rereferencing was applied. The derivative designation describes conversion of the deposited float arrays; it does not assert that the paper's later analysis transformations were already applied to this deposit. Physical amplitude units are not documented for the deposited .flo arrays; channel units and BrainVision units are n/a, with no assumed voltage scaling. Total header-measured represented duration is 6.401311111 hours.

Ethics
The study's paper states: The experiment was conducted in accordance with the Declaration of Helsinki and the protocol was approved by the Scientific and Research Ethics Committee of the Medical Research Council (Hungary; approval number: IV/2976-1/2021/EKU).

Quality report
The derivatives/neuralreport directory contains the sanitized light report and structural summary. Header/load checks cover all 128 recordings. The light analysis subset is the first three participants and returned no_signal_check; no task-decoding or calibrated-amplitude validity is claimed.
