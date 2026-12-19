# Reinforcement Learning: Generalization in CartPole

A small reinforcement learning project investigating how well a PPO agent generalizes when the CartPole environment changes, and whether training with noisy observations improves robustness.

## Project Overview

An agent can perform very well in its training environment but may struggle when the environment or the observations change. This project evaluates that generalization gap in Gymnasium's `CartPole-v1` environment.

The experiments compare:
- Agents trained in the standard environment.
- Agents trained with Gaussian noise added to their observations.

Both groups are evaluated in the same three test conditions, without retraining:
1. Standard CartPole.
2. CartPole with a longer pole (`length = 0.75`, compared with the default `0.5`).
3. CartPole with Gaussian observation noise (`noise_std = 0.05`).

## Methods

- **Environment:** Gymnasium `CartPole-v1`
- **Algorithm:** Proximal Policy Optimization (PPO)
- **Implementation:** Stable-Baselines3
- **Policy:** `MlpPolicy`
- **Training duration:** 20,000 timesteps per agent
- **Random seeds:** 42, 123, and 2026
- **Evaluation:** 20 episodes per trained agent and test condition
- **Robustness method:** Gaussian noise added to observations during training

The project uses a pre-built PPO implementation rather than implementing the algorithm from scratch.

## Experimental Setup

### 1. Baseline training

Three PPO agents are trained in the standard `CartPole-v1` environment, using seeds 42, 123, and 2026.

### 2. Generalization tests

The baseline agents are evaluated without additional training in:
- The standard environment.
- An environment with an increased pole length of 0.75.
- An environment where Gaussian noise with standard deviation 0.05 is added to observations.

### 3. Training with noisy observations

A second group of three PPO agents is trained with Gaussian observation noise (`noise_std = 0.05`). These agents are then evaluated, without retraining, under the same three test conditions.

## Results

The table reports the mean reward across the three seed-level evaluation means, together with the standard deviation across those three seed-level means. Each seed-level mean is calculated from 20 evaluation episodes.

| Training method | Standard environment | Longer pole (0.75) | Noisy observations (0.05) |
|---|---:|---:|---:|
| Standard training | 497.37 ± 3.20 | 498.07 ± 3.13 | 494.25 ± 9.44 |
| Noisy-observation training | 488.93 ± 13.83 | 483.70 ± 18.28 | 452.85 ± 55.09 |

## Key Findings

- Standard training achieved a higher mean reward than noisy-observation training in all three test conditions in these experiments.
- Increasing the pole length to 0.75 did not reduce the mean reward of the standard-training group in this evaluation.
- Under noisy observations, the standard-training group achieved `494.25 ± 9.44`, while the noisy-observation-training group achieved `452.85 ± 55.09`.
- The high standard deviation for noisy-observation training in the noisy-observation test indicates substantial variation across the three seeds.

In this experiment, adding observation noise during training did not improve generalization. This finding is limited to the environment changes, noise level, training setup, and seeds tested here.

## Limitations and Future Work

- Only three random seeds were used.
- Only one increased pole length and one observation-noise level were tested.
- The conclusions may differ with other PPO hyperparameters, training durations, environment parameters, or noise levels.
- Future experiments could test more seeds, a wider range of pole lengths and noise levels, and domain randomization of physical environment parameters.

## How to Run

The notebook was developed for Google Colab. To run it:

1. Open the notebook in Google Colab.
2. Run the installation cell to install Gymnasium and Stable-Baselines3.
3. Execute the notebook cells in order.

Main dependencies:

```bash
pip install "gymnasium[classic-control]" stable-baselines3
```

## Repository Contents

- `Reyyan_Eskicioglu_Reinforcement_Learning_Mini_Project.ipynb` — the project notebook, with explanations in Turkish and English.
- `README.md` — project overview, experimental setup, results, and conclusions.
