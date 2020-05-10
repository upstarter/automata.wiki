> I skate to where the puck is going to be, not to where it has been. — Wayne Gretsky

## Agent Strategies
### Dimensions for builtin, custom built, and/or third-party strategies:

1. *Environment*: **State Space** representation options
##### Note that each state-space representation has a corresponding action-selection/mem option so strategies will eventually be grouped.

    - search based (A* path finding, etc.)
    - graphical models (bayesian networks, etc.)
    - RL based (mdp, pompd, dec-pompd)
    - percept-based (c4 style percepts, or other)
2. *Reasoning*: **Action Selection** capabilities options
    - decision trees
    - utility ai
    - RL based (mdp, adp, td-learning, q-learning)
    - graphical models (bayesian, etc.)
    - c4 cognitive style (percept-trees and memories)
3. *Knowledge*: **Working, Short-term and Long-term Memory** options
    - state spaces (Working Memory)
    - blackboards
    - percept memories


### General
- break up the system heartbeat(update cycle) into supported abstract phases to improve designs?
- offline learning?