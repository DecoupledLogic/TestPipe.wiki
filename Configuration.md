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
| file.basePath            | path to test assets | Test assets include your test suite and feature configuration files and test data scripts.