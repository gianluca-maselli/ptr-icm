# Tackling Sparse Rewards through Intrinsically Motivated Sub-goal Discovery and Continual Skill Acquisition
This repository contains the implementation of the approach presented in our IEEE paper: 
[Tackling Sparse Rewards through Intrinsically Motivated Sub-goal Discovery and Continual Skill Acquisition](https://ieeexplore.ieee.org/document/11817079).

## Overview 
Sparse-reward environments represent a major challenge for Deep Reinforcement Learning (DRL), as agents must discover rewarding states without receiving intermediate feedback.
This work introduces a framework that tackles sparse-reward learning through intrinsically motivated exploration, autonomous sub-goal discovery, and continual skill acquisition.
Instead of relying exclusively on intrinsic motivation as an exploration bonus, our approach uses intrinsic signals to autonomously segment the agent's experience into intermediate goals. Each discovered sub-goal defines a local sparse-reward task, for which a goal-conditioned policy is learned and stored as a reusable behavioural module.By progressively composing these learned policies, the agent builds its own curriculum and extends its reach towards increasingly distant states, eventually solving the original task.\
The proposed architecture consists of two main components:
- **Intrinsic Curiosity Module (ICM)**: Drives exploration through intrinsic rewards based on the prediction error of a forward dynamics model.
- **Path Repeater (PTR)**: Learns goal-conditioned policies to reach autonomously discovered sub-goals and stores successful policies for subsequent reuse.

## Architecture
The learning process alternates between two phases:
1. **Intrinsically Motivated Exploration**: The ICM module explores the environment and collects trajectories. Candidate sub-goals are extracted from the visited states.
2. **Goal-Directed Skill Acquisition**: The PTR module selects a candidate sub-goal and learns a policy to reach it using a sparse reward signal.

A competence-based evaluation determines whether a learned policy is sufficiently reliable. Successful policies are stored in a behavioural library and reused to reach previously discovered states. Once a sub-goal has been mastered, exploration resumes from the state reached by the corresponding policy, allowing the agent to discover progressively more distant sub-goals.This process creates a sequence of reusable behavioural modules that can be composed into a longer-horizon policy.
 
## Methodology
The implementation combines the following techniques:
- Intrinsic Curiosity Module (ICM) for exploration.
- Double Deep Q-Network (Double DQN) for learning the exploratory policy.
- Noisy DQN for goal-conditioned policy learning.
- Prioritized Experience Replay for efficient policy optimization.
- Competence-based sub-goal validation.
- Continual skill acquisition through policy reuse and composition.

The visual input consists of the four most recent frames stacked together and processed by convolutional neural networks.

## Sub-goal Selection
During each exploration phase, multiple exploratory episodes are performed to generate a set of candidate sub-goals. In the Super Mario Bros environment, sub-goals are identified through the horizontal position reached by the agent. The selected sub-goal corresponds to the maximum horizontal position within one standard deviation of the mean of the candidate positions. This strategy avoids selecting goals that are either too easy or too difficult to achieve.

## Competence-Based Policy Validation
Each goal-conditioned policy is evaluated according to its competence:

**C(π_gᵢ) = (1/N) × Σⱼ₌₁ᴺ I[episodeⱼ reaches gᵢ]**

A policy is retained when its competence exceeds a predefined threshold. This ensures that only reliably achievable sub-goals become part of the agent's behavioural library.

## Installation
Clone the repository:

```
git clone https://github.com/gianluca-maselli/ptr-icm.git
cd ptr-icm
```
Install the required dependencies:

```
pip install -r requirements.txt
```
## Usage
To reproduce the experiments, first configure the environment and the corresponding experimental parameters. \
Run the training procedure using:\
```python train.py``` 
for the whole pipeline execution.\
```python train_icm_only.py```
for the ICM module training only.

## Paper
If you use this work in your research, please cite our paper:
```
@INPROCEEDINGS{11817079,
  author={Maselli, Gianluca and Santucci, Vieri Giuliano},
  booktitle={2026 IEEE International Conference on Development and Learning (ICDL)}, 
  title={Tackling Sparse Rewards Through Intrinsically Motivated Sub-Goal Discovery and Continual Skill Acquisition}, 
  year={2026},
  volume={},
  number={},
  pages={1-7},
  keywords={Learning (artificial intelligence);Printing;Modeling;Radio access networks;Regional area networks;Equations;Training;Modules (abstract algebra);Trajectory;Conferences},
  doi={10.1109/ICDL67399.2026.11817079}}
```

