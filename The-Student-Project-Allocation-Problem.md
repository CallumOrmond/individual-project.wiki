The Student Project Allocation Problem is discussed at length in section 2 of the dissertation which can be found [here](https://github.com/CallumOrmond/individual-project/wiki/Dissertation). This provides an overview of the problem.

### Set-Up
The goal of the algorithm is to match students to projects, where each agent has an ordered preference of the agents within the other group. Also, each project has a maximum number of students that can work on it and a supervising lecturer, this lecturer also has a maximum number of students over all their projects that they can supervise.

The set-up for this Algorithm is 3 groups, n students, m projects, and o lecturers. This is solved with the SPA Extended Gale-Shapley Algorithm, where a stable matching is guaranteed.

### How it Works
To produce a stable matching, the algorithm works using the pseudocode below:

![ZV4cL8J](https://user-images.githubusercontent.com/77451734/225332936-877fc9b5-84f5-4fd0-b315-37fdca26878a.png)


Also, each student has the following properties:

- **Preference Ranking** - this is a list that orders the group of projects from most preferable to least preferable.
- **Current Matching** - this is the project in the other group that they are proposed to.  

Lecturers also have the following properties:

- **Ranking**- this is a list that orders the group of students from most preferable to least preferable.
- **Projects**- This is a list of projects that the lecturer runs.
- **Capacity**- This is the maximum number of students that the lecturer can supervise over all their projects.  

Projects have the following properties:

- **Current Matching** - this is the student(s) that are currently matched with the project .
- **Capacity** - This is the maximum number of students that can be assigned to this project.

#### Start
The algorithm works by initially setting all agents to be free and unmatched. It then selects a student s, that is free and has a non-empty preference ranking. Next, p is set to s's most preferred project and l is set to the lecturer that runs that project. Then s and p are provisionally assigned to each other. After this, 3 more checks are done:

#### 1: Check for Over-Subscriptions
If p is over-subscribed, then the worst-ranked student according to the lecturer that runs the project is unassigned from the project.
Else If l is over-subscribed, then the worst student ranked by l that is assigned to a project that l runs, is unassigned from their project.  

#### 2: Check If The Project is Full  
If p is at capacity, then Sw is set to the worst student assigned to p according to the lecturer that runs it. Then for each student Si that is ranked worse than Sw on the lecturer's ranking and also finds p an acceptable project is found, then the delete function is called with the pair (Si, p).  

#### 3: Check If The Lecturer is Full  
If l is at capacity, then Sw is set to the worst student assigned to p according to the lecturer that runs it. Then for each student Si that is ranked worse than Sw on the lecturer ranking, the delete function is called with the pair (Si, pi), where pi is all the projects that l offers, and that Si finds acceptable.  

This then goes back to the start and is repeated until all students have a match, and a stable matching is found.

#### Delete Function
This takes a student and a project, then it removes the project from the student's Preference Ranking. Since projects don't have a preference ranking then the opposite operation is not required.

In this version, it is biased towards the students and is known as student-orientated, and the produced matching is known as the student-optimal matching, this version is shown in the code. There also exists a lecturer-oriented version.

More information about the problem can be found here:
- [Wiki]()- [Puthon Matching Libaray](https://matching.readthedocs.io/en/latest/discussion/student_allocation/)
- [Irving, Manlove's Paper on SPA](https://www.cs.cmu.edu/~dabraham/papers/aim04.pdf)
