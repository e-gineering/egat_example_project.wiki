The most basic set of tests are in a file called test_login.py in the 'egat_example_project/tests' directory. This is a simple set of tests to make sure that we can log into the webapp. Let's walk through some of the basic features Eg-AT is providing in this test.

## Sequential Test Set
The file contains a single Python class that subclasses the SequentialTestSet class from the `egat.testset` class. By subclassing SequentialTestSet we are telling the Eg-AT test runner that this class contains tests that should be run sequentially (as opposed to in a undefined order). By default, all methods whose names start with the substring 'test' will be run as tests. 

## Execution Groups
We also see a decorator on top of the TestLogin class. This decorator adds TestLogin to an "execution group." Execution groups are useful when you want to tell the test runner "If one of these tests fail, don't bother running the rest." This makes sense for our login test because if, for example, we aren't able to login because of a bug, we have no need to run the logout tests because we know they will fail. In this case our time savings because of the execution group won't be huge, but if we had some long-running tests it would definitely benefit us to make sure we used execution groups wherever possible. We can see that the name of this execution group is "cms.order_manager.tests.test_login.TestLogin". If we decorated other methods or classes with the execution group decorator and this same string, those methods would be added to this execution group.

## Configuration
Skip past the `setup` and `teardown` methods - you can read more about those on the [[Login Tests: Advanced]] page - and look at the first test method, `testOpenLoginPage`. In this method we are going to open the login page and make sure we see what we should: a text box for a username, a text box for a password, and a submit button. 

The first step is to tell Selenium to open up the login page in our browser.
```
self.browser.get(self.configuration['base_url'] + "/admin/login/")
```
We have access to `self.browser` because of some setup we did in our `setup` method, which we'll talk more about later. The `self.configuration` variable is what we want to focus on here. The Eg-AT test runner will set a dictionary called `configuration` on every TestSet subclass it runs. This dictionary can contain strings, numbers, lists and even other dictionaries, and it is defined in a configuration file. In this case we are expecting that the 'base_url' key has been defined in the configuration file, and we are using it as the beginning of the url to open the login page. 

Go ahead and open up 'tests/simple_login_config.json'. This is an Eg-AT configuration file. In it you can specify everything the test runner needs to know to run your tests. There is a 'tests' array with a list of tests to run, and a 'configuration' dictionary. We can run our tests by executing the command `egatest -c basic_login_config.json` from the tests/ directory. Go ahead and try it. 

You should see output like this in your console:
```python
test_login.TestLogin.testOpenLoginPage Success
test_login.TestLogin.testLoginAction Success
test_login.TestLogin.testLogoutAction Success
test_login.TestLogin.testLoggedOut Success
```

We can see that the Eg-AT test runner read the configuration file, dynamically loaded the `test_login` module, found our TestLogin class, ran the tests on it, and printed the results to the command line. It also saw our 'configuration' dictionary and loaded it up for our TestLogin class, so that when we called `self.configuration['base_url']` our base_url was waiting for us. 

To summarize: Any time you use a configuration file and define the 'configuration' key in that file Eg-AT will add your configuration dictionary to every TestSet subclass. So whenever you are executing tests you have access to all of your parameters in `self.configuration`. Every set of tests should make it easy to change the test parameters without changing code. You could have written it in yourself, but Eg-AT has done it for you.

## Failing Tests

## Conclusion
You've seen the basics of running tests with Eg-AT, but to explain some of the more advanced concepts going on in the TestLogin class, see the [[Login Tests: Advanced]] page.