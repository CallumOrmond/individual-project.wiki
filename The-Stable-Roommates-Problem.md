The Stable Roommates Problem is discussed at length in section 2 of the dissertation which can be found [here](https://github.com/CallumOrmond/individual-project/wiki/Dissertation). This provides an overview of the problem.

Each phase contains its own pseudocode.


### Set Up
The goal of the algorithm is to match people into pairs, where each agent has an ordered preference of the other agents within the group. This is done with Irving's Algorithm. Instances of the SR Problem are not guaranteed to be stable, but if there are then they will be found.

The set-up for this Algorithm is 1 group of people, **n** long, where **n** has to be even.

### How it Works
To produce a stable matching, the algorithm works using the code to the left, which is split into 2 phases. Each agent also has the following properties.

- **Preference Ranking** - this is a list that orders the other people from most preferable to least preferable.
- **Current Matching**- this is the agent that they are proposing to.  

#### Phase 1
Phase 1 is lines 1 - 10 in the code to the left. This phase is a version of Extended Gale-Shapley for 1 group. A free agent p is provisionally assigned to the highest ranked person on their preference list b, if someone else was assigned to b then remove this assignment. Then the Delete Function is called on b and each person less preferred than p on their preference list.

![349HDZT](https://user-images.githubusercontent.com/77451734/225331098-23830b7b-8f33-42ea-a4cb-4899e97525f9.png)

#### Phase 2
Phase 2 is lines 11 - 19. This phase rotations are removed. while some preference rankings have more than one ranking remaining, find a rotation in the preference rankings, and call the delete function on the pairs within the rotation. If at any point a preference list is empty, then there is no stable matching. If each ranking only has 1 agent remaining this is the stable matching.

![349HDZT](https://user-images.githubusercontent.com/77451734/225331130-a5ad7816-40dd-4c82-95a3-146b2fea334a.png)

#### Delete Function
This takes 2 people and removes each person from the other person's preference list.

#### Rotations
Simply rotations are cycles of ordered pairs. However, in practice, this can be a bit tricky. but it can be done by following the steps below:

- 1 - Start with an agent who has more than one preference left, A, and set not them as the original O.
- 2 - Now set S to agent A's second most preferred agent.
- 3 - Now set L to S's least preferred agent
- 4 - Finally set A to L and add the pair (L, S) to the rotation list
- 5 - Repeat step 2 onwards until S is the same agent as we started with, O

Once this is done, we are left with a list of pairs, whereas mentioned above these pairs are passed to the delete function where they are removed from each other's preference list.

In this version, there is only one group of people and thus no biases.


Other locations to read more about the problem:
- [Wikipedia](https://en.wikipedia.org/wiki/Stable_roommates_problem)
- [Python Matching Libaray](https://matching.readthedocs.io/en/latest/discussion/stable_roommates/)
- [Irving's Paper on SR](https://www.sciencedirect.com/science/article/abs/pii/0196677485900331)
