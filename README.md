GAF-CNN-GRU: Deep Learning for Network Intrusion Detection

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

Model Architecture

Network Traffic Data
↓
Data Preprocessing and Feature Selection
↓
Multivariate Time-Series Windows
↓
Gramian Angular Field Transformation
↓
Multi-Channel Image Representation
↓
CNN — Spatial Feature Extraction
↓
GRU — Temporal Feature Extraction
↓
Network Traffic Classification

The original architecture uses a modified MobileNet-inspired CNN to reduce model complexity and computational overhead, with a GRU providing the ability to retain information from previous observations.

Datasets
The original research was evaluated using two cybersecurity datasets:
Cranfield Embedded Systems Attack Dataset.
CIC-DDoS2019 Dataset, Canadian Institute for Cybersecurity.


H. Whitworth, S. Al-Rubaye, A. Tsourdos and J. Jiggins, "5G Aviation Networks Using Novel AI Approach for DDoS Detection," IEEE Access, vol. 11, 2023. DOI: 10.1109/ACCESS.2023.3296311
