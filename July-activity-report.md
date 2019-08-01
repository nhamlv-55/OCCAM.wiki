## Sort summary: 
In July, I have tried many combinations of different models, features, and approach and none of them worked. However, after all those failed experiments, I came to a much better understanding of the root of the problem. Accordingly, the report will contain 2 parts: what I have tried and why none of them worked.
## I. What I have tried:
In July, other than fixing various bugs and refactoring, I have implemented and tried 2 other types of approach in Reinforcement Learning: Q-Learning and imitation learning (DAgger).

Roughly speaking, in Reinforcement learning, there are a few main approaches:
- Try to optimize directly the Policy (Policy gradient and imitation learning): Given a state, predict a distribution of possible actions, and choose the one with the highest probability or choose a stochastic action.
- Try to optimize a "judge" (Q-learning): given a state and a possible action, predict a numerical value represent how good that action is at that state. The policy is implicit in this case: at each state, we just pick the action with the highest predicted score.

In June, I have implemented Policy Gradient, and in July I implemented Q-learning (and it's slight modification Double Q-learning), as well as DAgger. 

In term of features, I tried to include more meaningful statistics, such as how many times a function is called, etc.
