## Testing 

This page contains a brief overview of the testing for this project, for more information, section 6 in the [Dissertation](https://github.com/CallumOrmond/individual-project/wiki/Dissertation) covers this.

### End-to-End Testing

This is done with Protractor and covers the testing of the UI and checking that components appear correctly. It covers the following areas:

- Links to Home, algorithm, about and feedback page work
- Home page displays correctly
- Elements on all pages are displayed correctly
- Algorithm animation page displays correctly
- Algorithm animation page playback controls work as expected
- Algorithm animation page functionality works as expected

These were run through GitHub actions which would run the tests each time new additions were pushed to the repo.

### Correctness Testing 

This was done using Karma and is implemented within angular. These tests can be run using `ng test`. These tests covered testing that the matching algorithms produced stable matching, this was done by searching for blocking pairs, and if none were found then the matching was stable.

### Manual Testing

Consistent manual testing also took place, checking that the outcome of matchings looked correct and that there were no visual or logic errors 