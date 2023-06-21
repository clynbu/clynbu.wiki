Given that this is a fork that aims to incorporate changes from upstream, while adding it's own changes, merging can be messy. Unit testing aims to minimize the bugs that reach user testing. Creating unit tests is the default process, with multiple exceptions

This does not preclude user testing

Whenever you want to make a change write a unit test, or modify a unit test if one exists, that will test for the desired functionality. Since the change has not be added yet, the test is expected to fail. Add the change; the unit test should succeed then

Existing tests should be maintained unless the functionality to test is removed

If code changes makes a test fail, but the tested code receives correct input and gives correct output, fix the unit test

## When not to write unit tests
* If you're making a proof of concept
* If you're not sure the change will be merged
* If the code is a placeholder
* If it's planned to be replaced or there are no plans of further changes
* If you accomplish the same with an exception that files a bug report on behalf of the user, and attempts to continue execution. This requires that the tested section is not environment dependent, and to set a correct state, and revert side-effects
* For plain get / set functions
* For third-party code, like libraries
* If the code has no logic. That means no ifs, switches, formulas, etc.. If in doubt, test
* If the unit test is more complex than the code it is testing. This is subjective, if in doubt, test

## When to always write unit tests
* For fixes, to prevent regressions
* 

## How to write unit tests
* Arrange them in three parts
    1. Arrange: setup the testing environment
    2. Act: call the function(s) to test
    3. Assert: say if the test failed or succeeded
* One test may check for multiple conditions, but each condition has to be checked individually
* Do not test the same thing in multiple tests, even if one tests failing will make another test fail
* Even if there's known unintuitive internal workings, write tests for results, not to check for the internal workings