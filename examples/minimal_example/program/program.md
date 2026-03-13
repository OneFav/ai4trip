# Program: Sine Wave Mastery

## 1. Research Goal
Investigate the capacity of Neural Networks to approximate periodic functions, specifically $y = \sin(x)$.

## 2. Hypotheses
- **H1**: A 2-layer MLP with ReLU activation can approximate $\sin(x)$ within MSE < 0.01.
- **H2**: Adding noise to training data will improve generalization on unseen phases.

## 3. Plan
- **Exp01**: Baseline MLP on clean data.
- **Exp02**: MLP on noisy data.
