Application Configuration
-------------------------

TestPipe currently uses the app.config appSettings section to manage 
configuration. This is targeted to be changed to a custom app config section in
the next release.

TestPipe is not very knowledgeable of path (I know this is easy to fix). For
now many of the paths that are needed are hard coded in the app.config (eww!). 
There may be breaking changes on the way for configuration.

| Attribute                | Value          | Description                      |
| ------------------------ | -------------- | -------------------------------- |
| browser.plugins          | path to browser plugins folder | This should have the DLLs for the browser plugins (e.g. TestPipe.Selenium) that you want to use.
| test.suites              | "all" or specific tags | This indicates the test suites to run. If all, all test suites will be ran. If you include specific tags, only the suites that have the specified tag will be ran. |
| test.features            | "all" or specific tags | This indicates what features to run. If all, all features will be ran. If you include specific tags, only the features that have the specified tag will be ran. |
| test.scenarios           | "all" or specific tags | This indicates the feature scenarios to run. If all, all feature scenarios will be ran. If you include specific tags, only the feature scenarios that have the specified tag will be ran. |
| file.testSuite           | name of test suite xml file | This file is assumed to be included in the folder you configure as file.basePath. |
| file.basePath            | path to test assets | Test assets include your test suite and feature configuration files and test data scripts. |

Test Suite Configuration
------------------------

TestPipe reads an XML file for test suite configuration. The name of the file is 
determined by the file.testSuite configuration key in the app.config.

#### Suite (Root Node)

The root node of the XML file defines the name of the test suite (e.g. ```<Suite name="Google">```).

The root node has 2 child nodes: Setup and Feature. 

#### Setup

The Setup node defines various values used throughout TestPipe. The Setup values 
are stored in nodes named Var.

| Var Name                     | Value        | Description                    |
| ---------------------------- | ------------ | ------------------------------ |
| ApplicationKey               | Application ID (Guid) | This value is not currently used, but will be used to uniquely identify various applications in test reporting.
| BaseURL                      | URL of application | This is the root URL for the application. |
| Browser                      | "all" or specific tags | This indicates what features to run. If all, all features will be ran. If you include specific tags, only the features that have the specified tag will be ran. |
| db_connection                | database connection string | This is only used if database connectivity is necessary in your tests. There can be more than one connection string var and each should have a unique name. |
| Environment                  | name of environment being tested | In a multi-environment scenario (e.g dev, qa, staging, prod) you can have multiple config files or config transforms that will inform TestPipe of the environment context. This will also be used to identify environment tested in reports. |
| LoginURL                     | virtual path to login page | This is used to tell TestPipe where it can log in to the application. |
| LogoutURL                    | virtual path to logout page | This is used to tell TestPipe where it can log out of the application. |
| Wait_TimeInSeconds           | default timeout in seconds (uint) | This sets the default timeout for loading a page and locating elements on a page. |

#### Feature

The Feature node defines the features included in the test suite. The Feature
node has an attribute "title" that is the title of the feature and matches the
title in the feature file. The Feature node also has an attribute "name" which
is the numerical index of the feature. So, if your feature file looks is defined
as "Feature: 1. Search" your Feature node would be, 
```<Feature title="Search" name="1">```. The value of this node is the file name
of the Feature Configuration file.


<Suite name="Google">

	<Setup>
		<Var name="ApplicationKey">C5851267-AD37-482B-9762-A3FE5DF017EE</Var>
		<Var name="Browser">Firefox</Var>
		<Var name="BaseURL">http://www.bing.com/</Var>
		<Var name="db_connection">Data Source=localhost;Initial Catalog=Demo;Integrated Security=True</Var>
		<Var name="Environment">Prod</Var>
		<Var name="LoginURL"></Var>
		<Var name="LogoutURL"></Var>
		<Var name="Wait_TimeInSeconds">60.0</Var>
	</Setup>
	<Feature title="Search" name="1">Search_feature.xml</Feature>
</Suite>


Feature Configuration
---------------------

Coming soon, but not necessary for basic tests.


<Feature name="Search">

	<Scenario name="1">
		<Data>
			<User name="User">testuser1</User>
		</Data>
	</Scenario>
</Feature>
