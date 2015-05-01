The [[Login Tests: Basic]] page introduced some the of the easier Eg-AT concepts found in the tests/test_login.py module. In this section we will delve into some of more difficult and powerful concepts like parallelizing your tests, running them in multiple environments, and customizing their output.

## Setup and Teardown
If we look at the methods on the TestLogin class the first two that we see are the `setup` and `teardown` methods. These are special methods that will be recognized by the test runner and run before and after our tests are executed. Because this is a SequentialTestSet the test runner will call `setup` once, then run all of the test methods sequentially, and then call `teardown`. If we were using the UnorderedTestSet, `setup` and `teardown` would be called before and after every test method. 

In this particular case we are using our `setup` and `teardown` methods to boot up our browser using Selenium, and to shut it down when the tests have finished. These methods will be run whether or not tests pass or fail, so we can be sure that we will not be left with browsers hanging open if exceptions are raised during test execution. 

Our `setup` method contains a few more interesting pieces. We can see that it too has a decorator, and in the first line of the method body we are accessing the test environment. You can read about SharedResource decorators and test environments in the sections below.

## Multithreading

## Shared Resources

## Environments

## Test Output

## Selenium Debugging