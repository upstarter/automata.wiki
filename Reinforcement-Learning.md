## Q-learning, the simplest RL algorithm
1. initialize an array `Q(s, a)` arbitrarily (zeros, guesses)
2. Choose actions in any way, perhaps based on `Q`, such that all actions are taken in all state (infinitely often in the limit)
3. On each time step, change one element of the array:
    > &delta;Q(S<sub>t</sub>, A<sub>t</sub>) = &alpha;( R<sub>t+1</sub> + &gamma;max<sub>a</sub> Q(S<sub>t+1</sub>, a) = Q(S<sub>t</sub>, A<sub>t</sub>) )
4. If desired, reduce the step-size parameter &alpha; over time
    > *Theorem*: For an appropriate choice of reduction in &alpha;, `Q` converges to `q`*, and its greedy policy to an optimal policy `&pi;*`


Learning optimal behavior without any model of the environment, for arbitrary MDPs!