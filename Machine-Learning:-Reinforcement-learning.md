A supervised algorithm but the only information is a reward, and it's received after the agent (algorithm) applying the actions over the ambient (problem). The algorithm finds the most optimal way to get the reward.

Types:
- On-policy: the agent makes the action, receives the reward and learns from it. The same policy is used to evaluate and improve. Example: SARSA
- Off-policy: uses behavioral policy to explore and learn and the target policy to improve.

## Q Learning

It observes the rewards in short-term and long-term.

## Deep-Q-Network

Differences:
- Experience replay: stores actions and statuses in memory to process them on a neural network and learn from it
- Two neural networks in use in order to prevent instability

## SARSA

An On-Policy algorithm that uses the Temporal Differences methodology.