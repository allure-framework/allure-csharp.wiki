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
[https://github.com/allure-framework/allure-csharp/blob/master/allure-csharp-commons-v2/Allure.Commons/AllureLifecycle.cs](AllureLifecycle class) provides methods for test engine events processing.
### Container Events
* StartTestContainer
* UpdateTestContainer
* StopTestContainer
* WriteTestContainer

### Fixture Events
* StartBeforeFixture
* StartAfterFixture
* UpdateFixture
* StopFixture

### Testcase Events
* StartTestCase
* UpdateTestCase
* AddScreenDiff - adds needed artifacts to the current lifecycle test case to be used with [screen-diff-plugin](https://github.com/allure-framework/allure2/tree/master/plugins/screen-diff-plugin)
* StopTestCase
* WriteTestCase

### Step Events
* StartStep
* UpdateStep
* StopStep

### Attachment Events
* AddAttachment - adds attachment to the current lifecycle executable item