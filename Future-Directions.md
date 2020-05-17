> I skate to where the puck is going to be, not to where it has been. — Wayne Gretsky

## Agent Strategies
### Priorities for builtin, custom built, third-party automaton types:

1. *Environment*: **State Space** representation options
    1. graphical models
        1. behavior trees (**current**)
        2. generalized search based (path finding, etc.)
        3. bayesian networks
    2. RL based ([Predictive State Representations](http://web.eecs.umich.edu/~baveja/Papers/psr.pdf) (macro-actions, options), mdp, pompd, dec-pompd)
    3. percept-based (c4 style percepts, etc.)

    Note that each state-space representation has a corresponding action-selection/mem option so strategies will eventually be grouped. (*Optimal Sequential Decisions*, etc.)

2. *Reasoning*: **Action Selection** capabilities options
    1. utility ai
    2. graphical models (decision trees, bayesian, etc.)
    3. RL based (mdp, adp, td-learning, deep q-learning)
    4. c4 cognitive style (percept-trees and memories)
3. *Knowledge*: **Working, Short-term and Long-term Memory** options
    1. state spaces (Working Memory)
    2. blackboards
    3. percept memories


### General
#### Behavior Trees
  - break up the system heartbeat(update cycle) into supported abstract phases to improve designs?

- offline learning?

### RL Example Tutorials
- grid world
- optimize an investment portfolio
- trade currencies
