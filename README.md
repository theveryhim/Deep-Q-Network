# Deep Q-Network (DQN) for Nonlinear Tracking Control

This assignment focuses on applying Deep Reinforcement Learning to solve a challenging **nonlinear tracking control problem**. The objective is to enable an agent to control a two-state nonlinear system (with sine and tanh dynamics) to accurately follow a moving reference signal. This task transitions from traditional tabular RL to modern Deep Reinforcement Learning using a **Deep Q-Network (DQN)**.

The RL setup involves defining the agent's observation space (error and reference states), discretizing the continuous control input into a finite action space, and formulating a dense reward function based on minimizing tracking error. The assignment involves implementing the core components of a DQN agent, including the Q-Network, Replay Buffer, and the learning process, and then analyzing its performance and theoretical underpinnings.

## Key Concepts Covered

*   **Deep Q-Network (DQN)**: Approximating Q-values with neural networks for continuous state spaces.
*   **Nonlinear Control Systems**: Dealing with complex system dynamics.
*   **Tracking Control**: Making a system follow a desired trajectory.
*   **State Definition**: Combining error and reference signals into an observation space.
*   **Action Discretization**: Handling continuous control inputs in a value-based RL framework.
*   **Dense Reward Function**: Designing rewards for stability and error minimization.
*   **Experience Replay**: Breaking temporal correlations and stabilizing training.
*   **Target Network**: Addressing the "moving target problem" for stable Q-learning.
*   **Epsilon-Greedy Exploration**: Balancing exploration and exploitation during training.
*   **Comparison of RL Problems**: Analyzing the differences between discrete (Grid World) and continuous control problems.
*   **Value-Based vs. Policy-Based RL**: Discussing the trade-offs of DQN against methods like DDPG.
*   **Dense vs. Sparse Rewards**: Implications for learning speed and creativity.
*   **Model-Free vs. Model-Based Control**: Understanding when RL is appropriate versus classical control methods.

## Setup and Hyperparameters

*   Definition of critical DQN hyperparameters (e.g., `STATE_SIZE`, `ACTION_SIZE`, `GAMMA`, `BUFFER_SIZE`).
*   **Question 1**: Explanation of why the frozen target network is necessary for stability in DQN, particularly considering the "moving target" issue in the Bellman equation.

## The Agent and Replay Buffer

*   Implementation of the `QNetwork` (a feedforward neural network).
*   Implementation of the `ReplayBuffer` for storing and sampling experiences.
*   Implementation of the `DQNAgent` class:
    *   Initialization of local and target Q-networks.
    *   `step` method for experience storage and learning trigger.
    *   `act` method for epsilon-greedy action selection.
    *   `learn` method for performing the Deep Q-Learning update using the target network.
    *   `soft_update` mechanism for the target network.

## The Control Environment

*   Implementation of the `ControlEnv` class:
    *   `_f_sys` method for the nonlinear system dynamics.
    *   `reset` method for initializing system and reference states.
    *   `step` method for executing actions, evolving the system, and calculating rewards.

## Training the Agent

*   The main training loop for the DQN agent over multiple episodes.
*   Application of epsilon-greedy strategy with decay.
*   Tracking and plotting of episodic scores to visualize learning progress.

## Simulation and Validation

*   Post-training simulation of the learned policy on a specific initial condition.
*   Visualization of tracking performance (state vs. reference), tracking error, and control effort.
*   **Question 2.1**: Explanation of why continuous state spaces and system dynamics make control problems harder than Grid World.
*   **Question 2.2**: Hypothesizing why a discretized DQN might be more stable and learn faster than DDPG for simple control tasks.
*   **Question 3**: Analysis of dense reward functions (learning speed vs. creativity) and why RL would be "overkill" if the system model were perfectly known.

## Results and Visualizations

*   **DQN Training Performance**:
    *   ![Plot of Average Score vs. Episode Number](Figures/1.png)
*   **Final Tracking Performance of DQN Agent**:
    *   ![Plot of State 1 (x1 vs d1) over time](Figures/2.png)
*   **Tracking Error and Control Effort**:
    *   ![Plot of Control Input (uk) over time](Figures/3.png)