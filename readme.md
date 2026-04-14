# Introduction 
This project establishes a machine learning concept using PyTorch, known as **Deep Reinforcement Learning (DRL)**. In this case, we give the AI Model a "Goal" and a "Scoreboard", allowing it to evolve from a chaotic, random mover into a strategic player through sheer experience.

## 🧠 How the intelligence is built?
By utilizing a **Deep Q-Network (DQN)**, this architecture uses a neural network to approximate the **Q-value**—the expected long-term reward for taking a specific action in a specific state. Unlike traditional programming where we tell the snake "if food is left, go left," we let the snake discover these rules on its own.

## ⚖️ The Mathematical Heart: The Bellman Equation
To calculate these Q-values, the model relies on the Bellman Equation. This is the mathematical engine that allows the AI to consider not just the immediate reward, but the future potential of its current path.

The simplified logic used in our model.py is:

Q(s, a) = R + γ * max Q(s', a')

- Q(s, a): The current value of taking action a in state s .
- R (reward): The immediate feedback (e.g., +10 for food, -10 for death).
- γ (gamma): The Discount Factor. It determines how much the AI values future rewards. A high gamma makes the AI "patient".
- max Q(s', a'): The maximum predicted reward the AI can get from the Next State (s'). 

### The Reward-State Connection
The Bellman Equation creates a bridge between the Reward and the Next State. It teaches the snake that a move resulting in 0 reward is still "valuable" if it places the snake in a state directly next to the food. This allows the AI to plan multiple steps ahead, sacrificing short-term safety for long-term survival.

## 🔄 The Feedback Loop: How it Learns
The training process follows a continuous cycle:

1. Observe: The Agent (agent.py) receives the current State from the Environment (game.py).

2. Decide: The AI chooses an Action based on its current Q-value predictions.

3. Act: The snake moves, resulting in a Reward and a Next State.

4. Optimize: Using the Bellman Equation, the Trainer (model.py) adjusts the neural network's weights to reduce the error between its prediction and the actual outcome.


# 🚀 Setup and Usage

1. Prerequisites
    - Python 3.12
    - Virtual Environment (venv)

2. Installation

```
python -m venv venv
.\venv\Scripts\activate
pip install pygame-ce torch numpy matplotlib
```
3. Running the Project

```
python agent.py
```

## 📈 Monitoring Progress
As the training progresses, a live graph will show the Score and the Mean Score.

- 0-50 Games: The snake learns the boundaries.

- 50-100 Games: The snake begins navigating toward food.

- 100+ Games: The snake starts to master its own body growth and maximizes survival time.
