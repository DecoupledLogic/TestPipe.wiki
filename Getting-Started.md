

TestPipe does not currently have a GUI or test recorder (I think recorders are evil {rant}). To use it you have to know at least basic C# and OOP principles.

There is a demo project in the source code repository on GitHub, 
[https://github.com/charleslbryant/TestPipe/tree/master/source/demo](https://github.com/charleslbryant/TestPipe/tree/master/source/demo). This can be
used as a template to quickly get you running tests with TestPipe.

Installation
------------

To install TestPipe you should first create or identify the projects you want to
install it on. If you are starting from scratch, you will need to create a class project. If you want to separate tests from application definitions, you should create 2 class projects. 
One project will be used to hold the definition or model of the pages and 
controls you are testing. You can name it anything you like, but in this 
document we will call this project the TestPipe Pages project. The other project 
will hold the tests you want to run against the pages. We will call this project 
the TestPipe Specs project.

### NuGet Install

The easiest way to get started with TestPipe is to use the NuGet packages. 

#### One Project Setup

If you are using just one project, you just need to install the [TestPipe](https://www.nuget.org/packages/TestPipe/) and [TestPipe.Plugins.Selenium](https://www.nuget.org/packages/TestPipe.Plugins.Selenium/) packages. The TestPipe package installs the framework and TestPipe.Plugisn.Selenium installs a browser plug-in that allows you to drive browsers with Selenium WebDriver.

### Two Project Setup
If you are using 2 projects for specs and pages, there are two separate packages specifically for these projects. In 
the TestPipe Pages project, you will install the [TestPipe.Pages](https://www.nuget.org/packages/TestPipe.Pages/) package. In the 
TestPipe Specs project, you will install the [TestPipe.Specs](https://www.nuget.org/packages/TestPipe.Specs/) package and the [TestPipe.Plugins.Selenium](https://www.nuget.org/packages/TestPipe.Plugins.Selenium/) package.

### Manual Install

If you want to go hardcore, you can fork the TestPipe repository and build the 
solution and manually add the references, app.config settings, and folder 
structure. I won't go into how this is done.

There is a [Demo project](https://github.com/charleslbryant/TestPipe/tree/master/source/demo) in the source code that gives an example of how to setup a TestPipe testing environment.

Configuration
-------------

Here is were TestPipe needs some work (see [[Contributing]] :). We still have to 
do quite a bit of manual configuration to get things wired up properly. 

### App.config

In the TestPipe Pages project, update app.config. Set:

* **browser.plugins** to the location of the browser plug-ins foler.
* **file.basePath** to the location of the Data folder in your TestPipe.Specs 
    project.

### Test Suite and Feature Configuration

Set the Visual Studio, Copy to Output Directory property for any Test Suite and 
Feature Configuration files to "Copy if newer". This is something that needs to 
change. TestPipe should be able to find the file without it being in the output 
directory.

You can get more information about configuration on the [[Configuration]] page.

Writing Tests
-------------

If you are familiar with SpecFlow, writing tests is pretty much no different
than writing SpecFlow Feature and Step files. Until I get something better 
written you can view the [SpecFlow documentation](http://www.specflow.org/documentation/) or check out the [Demo project](https://github.com/charleslbryant/TestPipe/tree/master/source/demo).

Running Tests
-------------

To run or debug the tests, just use the runner for your test framework. For NUnit we 
recommend installing the [NUnit Test Adapter for Visual Studio](https://www.nuget.org/packages/NUnitTestAdapter/).

Troubleshooting
---------------

If you have problems running tests, try running it in the debugger, with no 
breakpoints, as you may get more information about the issue you are having. If
that doesn't work, please [submit a ticket](https://github.com/charleslbryant/TestPipe/issues).