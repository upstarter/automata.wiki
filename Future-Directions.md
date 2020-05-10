> I skate to where the puck is going to be, not to where it has been. — Wayne Gretsky

## Agent Strategies
### Dimensions for custom builtin and/or third-party strategies:
##### Note that each state-space representation will likely have a corresponding action-selection and memory options and vice versa, so any strategies will be grouped.

1. Environment Representations
    - **State Space** representation options ( *Support all?* )
        - search based & graphical models (A* path finding, etc.)
        - RL based (mdp, pompd, dec-pompd)
        - percept-based (c4 style percepts, or other..)
2. Reasoning
    - **Action Selection** options
        - decision trees
        - utility ai
        - RL based (mdp, adp, td-learning, q-learning, bayesian, etc.)
        - c4 cognitive style (percept-trees and memories)
3. Knowledge
    - **Working, Short-term and Long-term Memory** options
        - state spaces (working mem)
        - blackboards (short term mem)
        - percept memories (short & long term mem)


### General
- break up the system heartbeat(update cycle) into supported abstract phases to improve designs?
- offline learning?