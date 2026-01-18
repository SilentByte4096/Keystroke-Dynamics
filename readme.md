### User Verification Using Keystroke Dynamics with Recurrent Neural Networks

#### Project Overview

This project implements a user verification system based on keystroke dynamics, following the methodology described in Application of Recurrent Neural Networks for User Verification based on Keystroke Dynamics by Kobojek and Saeed. The system verifies a claimed user identity by analyzing the timing patterns of keystrokes rather than the typed content itself.

The task is formulated as a binary verification problem, where a user-specific classifier determines whether a given typing sample belongs to the genuine user or an impostor.

#### Dataset

The project uses the CMU Keystroke Dynamics Benchmark Dataset, where:

51 users type a fixed password
Each user provides 400 samples
Samples are distributed across 8 temporally separated sessions
Each sample contains timestamped key press and release events
Session information is critical and is used to simulate real-world behavioral drift.

#### Feature Extraction

Raw key events are transformed into timing-based sequences:
Dwell Time: Duration a key is held down (release time − press time)
Flight Time: Time between consecutive keys (next press − previous release)
These values are interleaved to form a single temporal sequence: [D₁, F₁, D₂, F₂, …, Dₙ]

This representation preserves temporal ordering and inter-key dependencies.

#### Data Normalization

All features are normalized using standard score normalization: x_normalized = (x − μ) / σ
Normalization statistics are computed only on training data and reused for testing data to avoid information leakage.

#### Verification Strategy

A user-dependent modeling approach is adopted:
A separate binary classifier is trained for each user
Genuine samples come from the claimed user
Impostor samples are drawn from other users
Positive and negative samples are balanced
This approach aligns with classical biometric system design and ensures scalability with respect to the number of users.

#### Train–Test Split

Data is split by session, not randomly:
Training sessions: 1–4
Testing sessions: 5–8
This enforces temporal generalization and prevents overfitting to short-term typing behavior.

#### Model Architecture

Each user is modeled using a Recurrent Neural Network:
Single LSTM layer (64 hidden units)
Dropout regularization (0.5)
Fully connected sigmoid output layer
Binary cross-entropy loss
Adam optimizer

Recurrent networks are chosen because keystroke dynamics data is sequential in nature.

#### Evaluation Metric

Performance is evaluated using Equal Error Rate (EER):
The decision threshold is swept from 0 to 1
False Accept Rate (FAR) and False Reject Rate (FRR) are computed
EER is the point where FAR equals FRR
EER is computed per user and then averaged across all users.

#### Implementation Notes

Python version: 3.11

Framework: PyTorch

Training is performed independently per user

#### Project Scope

This implementation focuses strictly on replicating the reference methodology. Extensions such as GRU models, artificial negative data generation, or continuous authentication are intentionally excluded from the core pipeline.
