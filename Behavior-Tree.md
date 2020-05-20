[Behavior Trees](https://en.wikipedia.org/wiki/Behavior_tree_(artificial_intelligence,_robotics_and_control))
are increasingly used in place of finite state machines (FSM's) and other AI
control architectures due to improved properties of modularity, flexibility,
reusability, and efficiency of implementation. They enable design/development scalability and efficiency and are a unique combination of state space representation and reasoning (*action-selection decision-scheme, where the user can customize the logic for traversal and lifecycle management*).


###### Behavior Tree Resources
- [CraftAI BT Grammar Basics](https://www.craft.ai/blog/bt-101-behavior-trees-grammar-basics/)

- [Behavior Tree Starter Kit (BTSK)](http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter06_The_Behavior_Tree_Starter_Kit.pdf) and corresponding [provided source code](https://github.com/aigamedev/btsk) and in particular [this file](https://github.com/aigamedev/btsk/blob/master/BehaviorTree.cpp).

- [BTSK Video](https://www.youtube.com/watch?v=n4aREFb3SsU)

- [Elixir Behavior Tree](https://github.com/jschomay/elixir-behavior-tree) and the corresponding [elixirconf talk](https://elixirforum.com/t/39-elixirconf-us-2018-behavior-trees-and-battleship-tapping-into-the-power-of-advanced-data-structures-jeff-schomay/16785)

- [Unified BT Framework](http://www.csc.kth.se/~almc/pdf/unified_bt_framework.pdf)

- [Parameterizing BT's](https://people.cs.umass.edu/~fmgarcia/Papers/Parameterizing%20Behavior%20Trees.pdf)

- [Lessons Learned on previous attempts](https://takinginitiative.wordpress.com/tag/behavior-trees/)


## STANDARD DECISION SCHEMES

### PRIORITIZED-LIST
march down a prioritized list of the children. The first
one that can run, does, but higher-priority siblings can always interrupt
the winner on subsequent ticks.

### SEQUENTIAL
run each of the children in order, skipping those that are not
currently relevant (and never revisiting it). When we reach the end of the 
list, the parent behavior is finished.
  
### SEQUENTIAL-LOOPING
same as above, but when we reach the end of the list, we start again.

### PROBABILISTIC
a random choice is made from among the relevant children. (Markovian Framework?)

### ONE-OFF
pick in a random or prioritized way but never repeat the same choice.
