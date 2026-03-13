# Experiment Card: Exp01 Baseline

- **ID**: exp01
- **Status**: Completed

## Objective
Train a simple MLP to predict $\sin(x)$ on $x \in [0, 2\pi]$.

## Setup
- **Data**: 1000 points sampled uniformly from $[0, 2\pi]$.
- **Model**: MLP(1 -> 64 -> 64 -> 1).
- **Optimizer**: Adam, lr=0.01.

## Metrics
- **MSE**: Mean Squared Error on held-out test set.
- **Visual**: Plot of Prediction vs Ground Truth.
