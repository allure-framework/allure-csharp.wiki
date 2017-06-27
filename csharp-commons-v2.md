# Allure 2 csharp-commons
.net core 2 implementation of [Allure 2 java-commons](https://github.com/allure-framework/allure-java/tree/master/allure-java-commons).
## Configuration
Optional `allureConfig.json` configuration file is expected in test runner working directory with the following content:
```
{
  "allure": {
    "directory": "allure-results",
    "cleanup": false
  }
}
```
* directory - allure results folder
* cleanup - perform results folder cleanup on AllureLifecycle initialization

Default values as given in upper config example will be used if no configuration file found.
 
## AllureLifecycle
