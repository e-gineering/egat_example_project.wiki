# Getting Started
This example project contains a [Django](https://www.djangoproject.com) website along with some tests that leverage Eg-AT. To begin, let's get the Django app running and then run the test suite.

1. First off, clone the project:

    `git clone https://github.com/egineering-llc/egat_example_project.git && cd egat_example_project`

1. Then we'll create a [virtualenv](https://virtualenv.pypa.io/en/latest/) to keep our Python packages separate from the system ones. This step is technically optional:

    `virtualenv env`

    `source /env/bin/activate`

1. Next we need to install the Python packages we depend on. This is done using [pip](https://pip.pypa.io/en/stable/)

    `pip install -r requirements.txt`

1. This project uses [Selenium](http://docs.seleniumhq.org) to drive the functional tests. You have already installed the Python API for Selenium, but you will also need [Firefox](http://firefox.com) and [Chrome](https://www.google.com/chrome/) installed on your system. In addition, Chrome needs a component named `chromedriver` to interface with Chrome. You can find installation instructions for `chromedriver` [here](https://sites.google.com/a/chromium.org/chromedriver/).

1. Now we can start up the webserver:

    `cd cms`

    `python manage.py runserver`