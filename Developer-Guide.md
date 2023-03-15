# Overview

This page contains some information on each of the important files in the project as well as about the algorithms that were added as a part of it. For more information on the inner workings of the site see Laim's [Wiki](https://github.com/liamlau/individual-project/wiki). Each section is labelled below:

- [Application Structure](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Developer-Guide)
- [How to Add New Algorithms](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Add-New-Algorithm)
- [Algorithm Implementation](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Algorithm-Implementation)
- [Algorithm Retrieval Service](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Algorithm-Retrieval)
- [Execution Service](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Execution-Service)
- [Playback Service](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Playback-Service)
- [Canvas Service](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Canvas-Service)

## Guide

Information on how each new feature was added is discussed at length in section 5 of the [Dissertation](https://github.com/CallumOrmond/individual-project/wiki/Dissertation)


### Prerequisites 

#### Install

To begin development on the app, follow the [installation guide](https://github.com/CallumOrmond/individual-project/wiki/How-to-Run) to download and host locally, this will allow changes to be reflected in the locally hosted version. 

#### Angular 

The project is built using angular, if you are not familiar with this framework then check out the [Angular](https://angular.io/) documentation.

### Important Files

`algorithm-retrieval.service.ts` Within this file all the static information on each algorithm is stored in a map <AlgorithmID, Algorithm>, where an algorithm is an object from the [Algorithm Interface](https://github.com/CallumOrmond/individual-project/blob/master/src/app/Algorithm.ts). This included names, help text, and code. More information on this can be found [here](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Algorithm-Retrieval). New entries to the map were added for each of the new algorithms added.

`MatchingAlgorithm` This file is a Superclass for all matching algorithm implementations. It contains lots of helper functions and variable declarations. It contains the main run() function that is called by the visualization service, which changes the functionality depending on the current matching algorithm. It also defines how each group of agents should be structured in the form of a map. more information can be found [here](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Matching-Algorithm-Implementations-%7C-Matching-Algorithm-ts). Some more helper functions were added to the class to support 1-group algorithms such as SR.


`canvas.service.ts` Within this file all the `redrawCanvas` function is defined. This function is used to redraw the canvas on each step of the visualization. It also contains all the functions that draw each part of the animation, from the agent circles to the preference lists. More information on this file can be found [here](https://github.com/liamlau/individual-project/wiki/Documentation-%7C-Important-Concepts-%7C-Canvas-Service)

This file was expanded upon, to support the drawing of the new algorithms. Functions were added to draw the agents within the SR animation and draw the brackets to show what projects are run by what lecturer in SPA.


### Matching Algorithm Files

#### Stable Roommates 

`StableRoomMates.ts` This is the abstract class for the SR problem, it extends the `MatchingAlgorithm` superclass. It also overrides 2 functions from the superclass, these methods are used to generate preferences and populate preferences since the default versions are for 2-group matching problems.

`smp-room-irv.service.ts` This file extends `StableRoomMates` and contains the implementation of the algorithm to solve SR within the `match` function. It also contains the override generateAgents function which instantiates all the agents for the problem.

#### Student Project Allocation

`StudentProjectAllocation.ts` This is the abstract class for the SPA problem, it extends the `MatchingAlgorithm` superclass. It also overrides 2 functions from the superclass, these methods are used to generate preferences and populate preferences since there is the added 3rd group within this problem.

`spa-student-egs.service.ts` This file extends `StudentProjectAllocation` and contains the implementation of the algorithm to solve SPA within the `match` function. It also contains the override generateAgents function which instantiates all the agents for the problem.


#### Hospital-Residents (Hospital-Orientated)

`hr-hospital-egs.service.ts` This file contains the implementation of the algorithm to solve HR/H within the `match` function. It also contains the override generateAgents function which instantiates all the agents for the problem. This file extends the `GaleShapley` class, which is used to define all the functions needed.

