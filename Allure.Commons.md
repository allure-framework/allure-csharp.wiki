.Net implementation of [Allure java-commons](https://github.com/allure-framework/allure-java/tree/master/allure-java-commons).

Can be targeted either by .net 4.6.* or .net standard 2.0 projects.
## Configuration
Allure lifecycle reads configuration from `allureConfig.json` file which should be placed to the same location with `Allure.Commons.dll`

Raw json configuration can be accessed from `AllureLifeCycle.Instance.JsonConfiguration` to extend configuration by adapters.

Base configuration params are stored in `AllureLifeCycle.Instance.Configuration`

Allure configuration section is used to setup output directory and link patterns, e.g.:
```
{
  "allure": {
    "directory": "allure-results", // optional, default value is "allure-results"
    "title": "custom run title", // optional
    "links": //optional 
    [
      "https://example.org/{link}",
      "https://example.org/{issue}",
      "https://example.org/{tms}"
    ]
  }
}
```
All 
Link pattern placeholders will be replaced with URL value of corresponding link type, e.g.

`link(type: "issue", url: "BUG-01") => https://example.org/BUG-01`

## AllureLifecycle
[AllureLifecycle](https://github.com/allure-framework/allure-csharp/blob/master/Allure.Commons/AllureLifecycle.cs) class provides methods for test engine events processing.

Use `AllureLifecycle.Instance` property to access.

### Fixture Events
* StartBeforeFixture
* StartAfterFixture
* UpdateFixture
* StopFixture

### Testcase Events
* StartTestCase
* UpdateTestCase
* StopTestCase
* WriteTestCase

### Step Events
* StartStep
* UpdateStep
* StopStep

### Attachment Events
* AddAttachment - adds attachment to the current lifecycle executable item
* AddScreenDiff - adds needed artifacts to the test case with given uuid to be used with [screen-diff-plugin](https://github.com/allure-framework/allure2/tree/master/plugins/screen-diff-plugin)

### Utility Methods
* CleanupResultDirectory - can be used in test run setup to clean old result files

## Troubleshooting