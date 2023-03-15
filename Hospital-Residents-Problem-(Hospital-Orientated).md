The Hospital Residents' Problem (Hospital-Orientated) is discussed at length in section 2 of the dissertation which can be found [here](https://github.com/CallumOrmond/individual-project/wiki/Dissertation). This provides an overview of the problem.

Also, the resident-oriented version was previously implemented and information on this can be found [here](https://github.com/liamlau/individual-project/wiki/Design-%7C-Hospital-Residents-Problem)

Each phase contains its own pseudocode.


### Set-Up
The goal of the algorithm is to match residents to hospitals, where each agent has an ordered preference of the agents within the other group. This is done with the HR Extended Gale-Shapley Algorithm, where a stable matching is guaranteed.

The set-up for this Algorithm is 2 groups, n residents, and m hospitals.

### How it Works
To produce a stable matching, the algorithm works using the pseudocode below:

![61058381-a61e-400a-900a-723e2984357d](https://user-images.githubusercontent.com/77451734/225335256-a2974725-8ce5-4a98-8f46-2282008cdcf7.png)

Also, each agent has the following properties:

- **Preference Ranking** - this is a list that orders the other group of people from most preferable to least preferable.
- **Current Matching** - this is the agent in the other group that they are proposed to.  

Hospitals also have the additional property Capacity - this is the maximum number of residents they are allowed to be matched with. Note, they are allowed to be matched with less.

The algorithm works by selecting a hospital h that is undersubscribed and has a resident r on their preference ranking that they are not already assigned to. resident r is provisionally assigned to hospital h that is not matched with a hospital, r proposes to their highest-ranked hospital, if the hospital is at capacity, then the least preferred resident is removed and set to be free (not matched). now r is provisionally assigned to the hospital.

If the hospital is now at capacity, then s is set to the least preferred resident out of the hospital's assigned residents, and each resident less preferred than s on the hospital's preference ranking is passed to the delete function along with the hospital. This is repeated until a stable matching is found.

#### Delete Function
This takes a resident and a hospital, then it removes the resident from the hospital's Preference Ranking, and the hospital from the resident's Preference Ranking

In this version, it is biased towards the residents and is known as resident-orientated, and the produced matching is known as the resident-optimal matching, this version is shown in code. The hospital-oriented version has a page of its own.

More information on this problem can be found here:
- [Wikipedia](https://en.wikipedia.org/wiki/National_Resident_Matching_Program)
- [Ptyhon Matching Libaray](https://matching.readthedocs.io/en/latest/discussion/hospital_resident/)
- [D. Manlove's Paper on HR](http://eprints.gla.ac.uk/115765/1/115765.pdf)