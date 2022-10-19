# Stable Marriage Problem - **Added**

Gale and Shapley proved that for any instance of the Classical Stable Marriage problem, there exists at least one solution which can be obtained using the Gale Shapley Algorithm. This algorithm takes O(n^2) time for an input of size n. They also noted that the result came out to be man optimal i.e every man was paired with the best partner he could have in any possible matching.
McVitie and Wilson later noted that the man-optimality was at the cost of women's choice. Each women was paired with the worst partner that she could have in any possible matching. Hence, a man optimal matching can be considered a woman pessimal matching.
Gusfield and Irving noted that whatever be the order of proposals by men, the resulting matching will always be same.

From [Here](https://iq.opengenus.org/variantsofstablematching/#:~:text=Stable%20marriage%20problem%20with%20indifference,our%20day%20to%20day%20life.)

## Variations 

### Indifference - **Could Add**
Stable marriage problem with indifference is a slight variation of the classical stable marriage problem. By indifference we mean that there is a possibility of a person having no top preference, meaning that more than one people can be ranked at the same position. This is quite plausible in our day-to-day life

### Stable marriage with ties - **Could Add**

Where 2 people can tie on there number 1 preference or other preferences. To re-evaluate the stable marriage with blocking pairs. A pair can be viewed as a blocking pair if:  

- If both the people are better off, or  
- Neither would be worse off, or  
- One would be better off and the other no worse off.  

These 3 possibilities give rise to the notions of  

- Weak stability
- Super stablility
- Strong stability, respectively.

### Stable marriage with incomplete lists

When the preference lists are incomplete, the 3 notions of stability yield a slightly different result.
Incomplete lists mean that the lists can contain less than n people where n is the number of participants in each set. This gives rise to the possibility that a person can remain unmatched even after participating the matching.

# Stable Roommates Problem - **Could Add**

In a given instance of the stable-roommates problem (SRP), each of 2n participants ranks the others in strict order of preference. A matching is a set of n disjoint pairs of participants. A matching M in an instance of SRP is stable if there are no two participants x and y, each of whom prefers the other to their partner in M. Such a pair is said to block M, or to be a blocking pair with respect to M.

Phase 1  



From [Here](https://en.wikipedia.org/wiki/Stable_roommates_problem)

Good Video [Here](https://www.youtube.com/watch?v=5QLxAp8mRKo)









