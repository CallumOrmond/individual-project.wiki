# User Inputs 

This is done within `edit-preferences-dialog.component.ts`. This component provides the HTML page that allows the user to input their preferences and then provides the function to update the current algorithm preferences and re-run it. This is done by first re-initialising the canvas service, then by calling `this.playbackService.setAlgorithm` with the new number of agents and the new preference lists. This will call the `run` function within `MatchingAlgorithm` and instead of generating random preferences, it will use the ones passed.

The input boxes are dynamically generated using Angulars *ngFor. This allows looping within the HTML file. Each time any of the boxes are changes or updated the function `generateMissingPreferences` is called. Within here the inputs are validated and missing preferences can be updated reflecting on the HTML page as well. 

The Generate button calls `callGenerateAlgorithmPreferences`, which converts the information from the current input boxes to the correct data structure to pass with `this.playbackService.setAlgorithm`, which is a map from <String: agentID, Array: agentID list for preferences>.