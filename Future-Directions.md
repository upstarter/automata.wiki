> I skate to where the puck is going to be, not to where it has been. — Wayne Gretsky

## Agent Strategies
### Potential custom builtin and/or third-party strategies:
#### Note that each state space representation will likely have a corresponding action-selection and memory option so any strategies will be grouped.
1. agent **State Space** (environment) representation options ( *Support all?* )
    - search based (path finding — A*, etc.)
    - RL based (mdp, pompd, dec-pompd)
    - percept-based (c4 style percepts, or other..)
2. agent **Action Selection** options (*reasoning*)
    - decision trees
    - RL based (mdp, adp, td-learning, q-learning, bayesian, etc.)
    - utility ai
    - c4 cognitive style (percept-trees and memories)
3. agent **Working, Short-term and Long-term Memory** options (*knowledge*)
    - state spaces (working mem)
    - blackboards (short term mem)
    - percept memories (short & long term mem)


### General
- break up the system heartbeat(update cycle) into supported abstract phases to improve designs?
- offline learning?