## Guide

Information on how each new feature was added is discussed at length in section 5 of the [Dissertation](https://github.com/CallumOrmond/individual-project/wiki/Dissertation)


### Prerequisites 

#### Install

To begin development on the app, follow the [installation guide](https://github.com/CallumOrmond/individual-project/wiki/How-to-Run) to download and host locally, this will allow changes to be reflected in the locally hosted version. 

#### Angular 

The project is built using angular, if you are not familiar with this framework then check out the [Angular](https://angular.io/) documentation.

### Important Files Not Changed 

`algorithm-retrieval.service.ts` Within this file all the static information on each algorithm is stored in a map <AlgorithmID, Algorithm>, where an algorithm is an object from the [Algorithm Interface](https://github.com/CallumOrmond/individual-project/blob/master/src/app/Algorithm.ts). This included names, help text, and code. More information on this can be found [here](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Algorithm-Retrieval).

`MatchingAlgorithm` This file is a Superclass for all matching algorithm implementations. It contains lots of helper functions and variable declarations. It contains the main run() function that is called by the visualization service, which changes the functionality depending on the current matching algorithm. It also defined how each group of agents should be structured in the form of a map. more information can be found [here](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Matching-Algorithm-Implementations-%7C-Matching-Algorithm-ts).
