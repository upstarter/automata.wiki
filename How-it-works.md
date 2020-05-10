
### How it works

#### High Level Overview

##### The Automata supervision tree(s)
![automata supervision tree diagram](https://github.com/upstarter/automata/blob/master/sup_tree.png)

There are 4 Layers in the supervision tree below the Application
supervisor.

###### The Blackboard

- Global Blackboard
  - all nodes share this knowledge store
  - the automata will act upon seeing certain data changes in the global blackboard
- Individual Node Blackboards
  - node blackboards use protected tables for knowledge sharing – all processes can read, one process has write access
  - the automaton will act upon seeing certain data changes in the global blackboard

