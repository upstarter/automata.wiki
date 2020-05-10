> I skate to where the puck is going to be, not to where it has been. — Wayne Gretsky

## Agent Strategies
### Dimensions for builtin, custom built, and/or third-party strategies:

1. *Environment*: **State Space** representation options
    - graphical models (behavior trees, bayesian networks, etc.)
    - search based (A* path finding, etc.)
    - RL based (mdp, pompd, dec-pompd)
    - percept-based (c4 style percepts, or other)

    Note that each state-space representation has a corresponding action-selection/mem option so strategies will eventually be grouped.

2. *Reasoning*: **Action Selection** capabilities options
    - utility ai
    - graphical models (decision trees, bayesian, etc.)
    - RL based (mdp, adp, td-learning, q-learning)
    - c4 cognitive style (percept-trees and memories)
3. *Knowledge*: **Working, Short-term and Long-term Memory** options
    - state spaces (Working Memory)
    - blackboards
    - percept memories


### General
- break up the system heartbeat(update cycle) into supported abstract phases to improve designs?
- offline learning?