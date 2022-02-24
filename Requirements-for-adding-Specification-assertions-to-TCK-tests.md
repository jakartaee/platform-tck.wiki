# Requirements for adding Specification assertions to TCK tests

We need more discussion around the requirements for adding assertions to new TCK tests.  From current discussions up to now, no determination has been made yet as to whether new Specification TCK tests should include assertions IDs or if a different approach should be used.

References:
* [Platform TCK Call #7 ](https://docs.google.com/document/d/1V1dDLJkd14EDRMPeuI0VzPtU4Lbli8FFBd1pLDLlOrY/edit#) talked about test assertions ([also watch recording of call](youtu.be/LrqJWKsrwJ4)).
* [Platform TCK mailing list discussion on Assertion IDs](https://www.eclipse.org/lists/jakartaee-tck-dev/threads.html#01494).
* [JCP TCK doc](https://jcp.org/en/resources/guide-tck) (see reference links near end of document).
* Oasis document on [test assertions.](https://www.oasis-open.org/committees/download.php/44696/taguidelines-v1.0-wd02.pdf).
* W3C document on [test assertions.](https://www.w3.org/TR/qaframe-spec/).

The historic purpose of maintaining a list of assertions is to identify the *important* test cases to cover with TCK tests (see the above JCP TCK doc link for a thorough description of the process).  Such that the list of test assertions to cover writing tests for, is created before any TCK tests are added for a new Specification release.  

Also remember that the [TCK Process 1.1 document](https://jakarta.ee/committees/specification/tckprocess/) describes test assertions:
* The following scenarios are considered in scope for test challenges:
  * Claims that a test assertion conflicts with the specification.
  *  Claims that a test asserts requirements over and above that of the specification.
  *  Claims that an assertion of the specification is not sufficiently implementable.
  *  Claims that a test is not portable or depends on a particular implementation.

