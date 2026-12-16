GAF-CNN-GRU: Deep Learning for Network Intrusion Detection

------------------------------------------------------ Version 1 -------------------------------------------------------------

Overview

This repository provides a Python implementation of the methodology developed as part of my research at Cranfield University, published in IEEE Access in 2023.
The project explores the application of computer vision and sequential deep learning to network intrusion detection, specifically identifying changes in network behaviour associated with Distributed Denial-of-Service (DDoS) attacks.
Rather than applying machine learning directly to tabular network statistics, the approach converts multivariate time-series data into image representations, allowing the model to learn both spatial and temporal relationships between network observations.

Although originally developed for 5G-enabled aviation networks, the underlying methodology has wider applications across cybersecurity, critical infrastructure, telecommunications and multivariate time-series classification.

Key Concepts
-Multivariate time-series classification.
-Time-series imaging using Gramian Angular Fields (GAFs).
-Sliding-window data processing.
-Statistical analysis and feature selection.
-Multi-channel convolutional feature extraction.
-Sequential learning using Gated Recurrent Units (GRUs).
-Detection of transitions between benign and malicious network behaviour.
-Lightweight deep learning for resource-constrained environments.

Methodology

The proposed methodology combines computer vision and recurrent neural networks to identify changes in the underlying state of a network.
-Data preprocessing: Clean, normalise and prepare network traffic statistics.
-Feature selection: Identify informative features whilst reducing redundancy.
-Window generation: Segment continuous network observations into localised time-series windows.
-Time-series imaging: Convert individual feature sequences into Gramian Angular Field representations.
-Spatial feature extraction: Use a lightweight CNN to extract patterns from the resulting images.
-Temporal feature extraction: Use a GRU to learn dependencies between sequential observations.
-Classification: Identify benign and malicious network behaviour.


The original architecture uses a modified MobileNet-inspired CNN to reduce model complexity and computational overhead, with a GRU providing the ability to retain information from previous observations.

Datasets
The original research was evaluated using two cybersecurity datasets:
Cranfield Embedded Systems Attack Dataset.
CIC-DDoS2019 Dataset, Canadian Institute for Cybersecurity.


H. Whitworth, S. Al-Rubaye, A. Tsourdos and J. Jiggins, "5G Aviation Networks Using Novel AI Approach for DDoS Detection," IEEE Access, vol. 11, 2023. DOI: 10.1109/ACCESS.2023.3296311

------------------------------------------------------ Version 2 -------------------------------------------------------------

Version 2 is an updated set of this work as described below:

Initial work (given above) demonstrated that the method performs well when training and testing data are drawn from the same capture day. However, a deployed Intrusion Detection System (IDS) within an air-side aviation edge network will encounter traffic that differs from that on which it was trained. To evaluate this we train on the CIC-DDoS2019 12 January capture and test on the 11 March capture. During this process three key issues were identified:

-Day-to-Day Shift: The Syn attack on 11 March runs at a far lower rate and carries a small payload, whereas on 12 January it carries none. Models built on payload and timing features classified the slower Syn traffic as benign.
-Label Overlap: Flows labelled UDP-Lag on 12 January match Syn on every principal feature, and the 11 March UDP-Lag capture is 84% Syn. These classes have therefore been merged.
Validation Saturation: Once the classes were merged, same-day validation scored approximately 1.0 for nearly every setting and was no longer able to distinguish between configurations or detect the shift that determines test performance.
-Tuning settings by inspecting test results would compromise the integrity of the evaluation. As such, all selection is now performed on validation data only. Validation is taken from the first 20% (by time) of each stream from the other capture day, representing a small labelled calibration sample from the deployment network, with testing carried out on the remaining 80%.

Given this I decided to do the following improvements:

-Chronological Splits: 
Training, validation and test data are separated by time per capture, with no overlap between partitions.

-Non-Overlapping Windows:
Each flow appears in at most one window, preventing repeated sampling inflating results.

-Cross-Day Testing:
Training and testing are carried out on separate capture days, in both directions.

-Feature Modes: 
Features may be selected from the full set, with timing features removed, or from attack mechanism features only (TCP flags, window sizes, header lengths and packet counts).

-Magnitude Inputs: 
Log-scaled window statistics are passed to the GRU alongside the GAF images, retaining level information lost in the GAF normalisation.

Note: if possible run this with CUDA acceleration otherwise it is LONG.
