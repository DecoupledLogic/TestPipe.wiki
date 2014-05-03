Intro
-----

TestPipe is all about making test maintenance easier. So, TestPipe is 
opinionated. TestPipe is built around patterns and practices that make 
maintaining automated test suites easier. To make tests maintainable we had to remove some of the reasons for changing tests. So, we separated tests from the applications they test and also from
the underlying framework(s) used to drive the tests.

There is no way that we could build such an opinionated framework and be a good fit for every environment and scenario. If you see something that can be improved, let us know or send us
a pull request (see [[Contributing]]). 

TestPipe has a strong dependency on [SpecFlow](http://www.specflow.org/). I won't go into the particulars of of SpecFlow, but it is an excellent tool for BDD style testing. To run tests, TestPipe can use any unit test framework that SpecFlow supports, but we haven't tested this so don't hold us to it. TestPipe out the box is configured to run on [NUnit](http://www.nunit.org/).

TestPipe is built for testing web based applications so it needs a way to run
tests in the browser. The default browser driver is [Selenium
WebDriver](http://docs.seleniumhq.org/projects/webdriver/), but TestPipe is built with an abstract IBrowser interface so the browser can be driven with anything that implements this interface, even a class based on System.Net or [WatiN](http://watin.org/).