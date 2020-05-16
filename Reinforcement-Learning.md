## Q-learning, the simplest RL algorithm
1. initialize a *state-action table* (array) `Q(s, a)` arbitrarily (zeros, guesses)
2. Choose actions in any way, perhaps based on `Q`, such that all actions are taken in all state (infinitely often in the limit)
3. On each time step, change one element of the array:
    > &delta;Q(S<sub>t</sub>, A<sub>t</sub>) = &alpha;( R<sub>t+1</sub> + &gamma;max<sub>a</sub> Q(S<sub>t+1</sub>, a) = Q(S<sub>t</sub>, A<sub>t</sub>) )
4. If desired, reduce the step-size parameter &alpha; over time
    > *Theorem*: For an appropriate choice of reduction in &alpha;, `Q` converges to `q`*, and its greedy policy to an optimal policy &pi;\*

Learning optimal behavior without any model of the environment, for arbitrary MDPs!

The [Deep Q-Network](https://towardsdatascience.com/qrash-course-deep-q-networks-from-the-ground-up-1bbda41d3677) variant (which is sometimes even referred to simply as Deep Q-Learning or just Q-Learning) replaces the state-action table with a neural network in order to cope with large-scale tasks, where the number of possible state-action pairs can be enormous.

### Q-LEARNING EXAMPLE
![q-learning](https://github.com/upstarter/automata/blob/master/q-learning.png)

## Off-Policy (Q-LEARNING)

Learning about the value of a policy other than the policy being used to generate the trajectory 

**Update Policy** is how your agent learns the optimal policy, and **Behavior Policy** is how it behaves.

The reason that Q-learning is off-policy is that it updates its Q-values using the Q-value of the next state 𝑠′ and the greedy action 𝑎′. In other words, it estimates the return (total discounted future reward) for state-action pairs assuming a greedy policy were followed despite the fact that it's not following a greedy policy.

The reason that SARSA is on-policy is that it updates its Q-values using the Q-value of the next state 𝑠′ and the current policy's action 𝑎″. It estimates the return for state-action pairs assuming the current policy continues to be followed.

The distinction disappears if the current policy is a greedy policy. However, such an agent would not be good since it never explores.

We can see that the major difference is that **Q-Learning** is using

`Q(S,A)←Q(S,A)+α[R+γmax_aQ(S′,a)−Q(S,A)]` to update the Q value. While **SARSA** is using

`Q(S,A)←Q(S,A)+α[R+γQ(S′,A′)−Q(S,A)]` to update the Q value.

In Q-Learning, the agent learns the optimal policy using an absolute greedy policy and behaves using other policies such as ϵ-greedy policy. Because the update policy is different from the behavior policy, Q-Learning is *off-policy*.

## On-Policy (SARSA)
#### Learning about the value of a policy that is the same policy being used to generate the trajectory

In SARSA, the agent learns the optimal policy and behaves using the same policy such as the ϵ-greedy policy. Because the update policy is the same as the behavior policy, SARSA is *on-policy*.

### SARSA EXAMPLE
![sarsa](https://github.com/upstarter/automata/blob/master/sarsa.png)