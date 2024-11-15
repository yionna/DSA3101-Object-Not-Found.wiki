QLearningAgent:
Implements the Q-learning algorithm.  
Maintains a Q-table that maps states to action-value pairs.  
Uses the following hyperparameters:  
     alpha (learning rate): Controls how much new information updates the Q-values.  
     gamma (discount factor): Balances immediate rewards versus future rewards.  
     epsilon: Governs exploration versus exploitation when choosing actions.  
Uses state keys (derived from state dictionaries) to interact with the Q-table.  
Workflow:  
During training, the agent interacts with the MarketingEnv environment over multiple episodes.  
For each episode:  
     The environment is reset, and the agent interacts with it through actions (0 or 1).  
     The agent updates its Q-table using the Bellman equation:Q Q(s,a)←Q(s,a)+α[r+γa′max Q(s′,a′)−Q(s,a)]  
     The process repeats until the maximum time steps or terminal conditions are met  
