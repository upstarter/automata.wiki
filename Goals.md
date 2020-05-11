## Top 3 Goals (Team should not exceed 3 most important goals to focus on for now)
### Design Goals

1. Handling Timeouts: user-configurable at composite and/or component level? It seems both would be useful.
2. Reactive tree:
    1. How do we run user-defined updates async and tick tree until complete (provides reactivity since if/when conditions for a previously processed node change it can be re-activated, overtaking currently running process further in the tree). If so, does this require resetting all the nodes, etc.?

3. Processed subtrees: when composite node fails/succeeds, what all needs to happen?
    1. sequence: stop previously scheduled ticks

### Testing Goals
1. Formulate Testing Strategy & Document

## Goal Backlog
### Short Term Goals
- monitors: do we need to monitor the `Automata.AgentServer` and `Automaton.CompositeServer` so that when a consumer process crashes, the worker processes should have exits handled appropriately?
- Define protocols / data flows amongst control processes with a [contract checker](https://www.youtube.com/watch?v=rQIE22e0cW8) between all (cc is also an anti-corruption layer? A.K.A. embedded schema).
- abstractify BT's: allow current BT's to be swapped for other state space representations according to [Future Directions](https://github.com/upstarter/automata/wiki/Future-Directions)