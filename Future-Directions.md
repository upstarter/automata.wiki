> I skate to where the puck is going to be, not to where it has been. — Wayne Gretsky

## Agent Strategies
### Priorities for builtin, custom built, third-party automaton types:

1. *Environment*: **State Space** representation options
    1. graphical models
        1. behavior trees (**current**)
        2. search based (path finding, etc.)
        3. monte carlo, bayesian networks
    2. RL based (mdp, pompd, dec-pompd)
    3. percept-based (c4 style percepts, etc.)
    4. Predictive State Representations - a dynamical system can be usefully represented by multi-step, action-conditional predictions of future observations. State representations that are grounded in data in this
way may be easier to learn, generalize better, and be less dependent on accurate prior models than, for example, POMDP.


    Note that each state-space representation has a corresponding action-selection/mem option so strategies will eventually be grouped.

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