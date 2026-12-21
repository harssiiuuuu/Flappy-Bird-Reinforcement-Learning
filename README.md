# Flappy Bird Using Reinforcement Learning

A reinforcement learning-based AI agent designed to learn
and play Flappy Bird using a Deep Q-Network (DQN). The agent
learns through interaction with the game environment, rewards,
and penalties.

## Features

- Deep Q-Network (DQN) based learning
- Experience replay mechanism
- Automated agent training
- Reward-based decision-making
- Configurable hyperparameters using YAML
- Trained model saving and loading

## Tech Stack

- Python
- PyTorch
- Gymnasium
- Flappy Bird Gymnasium
- NumPy
- Matplotlib
- PyYAML

## Workflow

Game State → DQN Agent → Action → Reward → Experience Replay → Model Update

## Project Structure

```text
FLAPPY BIRD RL/
├── runs/
│   └── flappybirdv0.pt
├── agent.py
├── dqn.py
├── experience_replay.py
├── game_flappy_bird.py
├── parameters.yaml
├── requirements.txt
├── .gitignore
└── README.md
```

## Future Improvements

- Improve agent performance through hyperparameter tuning
- Implement Double DQN and Dueling DQN
- Experiment with alternative reinforcement learning algorithms
- Enhance training performance visualization

## Author

Harsh Yadav
Computer Science Engineering (AI & ML)
