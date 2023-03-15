# Initial Design
The inital design choices and decisions are outlined in the previous developers' wiki [here](https://github.com/liamlau/individual-project/wiki/Design-%7C-Initial-Thoughts-%7C-Development-Ideas). This followed the same problem specification and brief as this problem did.  

The design of the initial site was used as a basis for its extension, as new features followed the same style choices and implemented all the same features as other implemented algorithms.

# New Design 

### Stable Roommates

Information about Stable Roommates can be found [here](https://github.com/CallumOrmond/individual-project/wiki/The-Stable-Roommates-Problem), also more information on the design along with wireframes can be found in section 4 of the dissertation [here](https://github.com/CallumOrmond/individual-project/wiki/Dissertation).

The current animation implementation only supported the animation of 2 group-based matching
algorithms, so a new version was devised to support the addition of 1 group stable matching in
the form of stable roommates.  

This new version displayed agents within a circle so that within one group of agents the same
colour-coded lines could be displayed between them to show relationships.  

Since the proposals were not symmetric a method was needed to show the direction of the
proposals within the group. Thus existing lines were changed to have arrows indicating the
direction of a proposal.  

### Student Project Allocation

Information about Student Project Allocation can be found [here](https://github.com/CallumOrmond/individual-project/wiki/The-Student-Project-Allocation-Problem), also more information on the design along with wireframes can be found in section 4 of the dissertation [here](https://github.com/CallumOrmond/individual-project/wiki/Dissertation).

For the visualization of SPA, the existing 2 group matching that was used with the previous algorithms (SM) could be extended to include a visualization of the 3rd group and the connection between projects and lecturers.

This was added with a large bracket to show what projects are run by what lecturer, it also included all the information for the lecturers, their ranking and capacity.

### Hospital-Residents (Hostpiral-Orientated)

Information about Hospital-Residents can be found [here](https://github.com/CallumOrmond/individual-project/wiki/Hospital-Residents-Problem-(Hospital-Orientated)), also more information on the design along with wireframes can be found in section 4 of the dissertation [here](https://github.com/CallumOrmond/individual-project/wiki/Dissertation).

The addition of HR/H required no additional features for supporting visualization. The previous code used for HR/R could be used.

