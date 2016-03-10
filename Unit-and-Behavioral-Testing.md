## Unit Testing

Resharper and NUnit are listed to be the best frameworks that integrate with VS available so we're going to try using that. A simple unit test has been written and is located here:

* https://github.com/SCCapstone/imentor/tree/master/UnitTests

In addition, we are also investigating Karma, a testing environment designed specifically for AngularJS. Karma is the test runner used by Google, and supports a wide variety of user generated unit tests.

More information on Karma:
https://www.airpair.com/angularjs/posts/testing-angular-with-karma

## Behavioral Testing

We have used Selenium Webdriver for Behavioral Testing. Selenium allows us to simulate a user accessing the website, seeing specific elements, and making actions, covering all our fundamental goals for behavioral testing. Tests have been divided into three functions, each simulating a sequence of smaller test assertions in a reasonable order emulating a real user's navigation patterns. These functions cover all of the pages, test each page for essential elements and text, and all sequences start from the homepage, demonstrating realistic navigability.

Selenium Web-Driver example use:
http://www.guru99.com/first-webdriver-script.html
