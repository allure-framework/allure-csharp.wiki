Currently supports [SpecFlow](http://specflow.org/) 2.1 and 2.2.

Please use corresponding NuGet package version.
### Installation
Make sure your test project target framework is 4.6.2 or higher.

Install the latest version of [Specflow.Allure](https://www.nuget.org/packages/SpecFlow.Allure) nuget package.
### Usage
Just run your SpecFlow scenarios and find `allure-results` folder ready to generate Allure report.
#### Configuration
The plugin can be configured via `allureConfig.json`. Do not forget to copy it into test output folder.
### Features
#### Grouping
You can structure your scenarios in 3 Allure hierarchies using feature and scenario tags. 
Please read [report structure](https://docs.qameta.io/allure/latest/#_report_structure) Allure documentation section for the additional details. Hierarchies consist of the following levels:

**Suites**
* Parent Suite
* * Suite
* * * Sub Suite

**Behaviors**
* Epic
* * Feature
* * * Story

**Packages**
* Package
* * Class
* * * Method

The plugin uses `allure:grouping` configuration section to parse tags with the regular expression. If the expression contains a group the group will be used as hierarchy level name otherwise entire match will be used. For ex:

`^parentSuite:?(.+)` : the rest of any tag starting with `@parentSuite:` will be used as Parent Suite level name.

`^(ui|api)` : `@ui` or `@api` tag will be used as Parent Suite level name.

Check this [config example](https://github.com/allure-framework/allure-csharp/blob/master/Tests.SpecRun/allureConfig.json) as a starting point.

#### Tables conversion
Table arguments in SpecFlow steps can be converted either to step csv-attacments or step parameters in the Allure report. The conversion is configurable in `specflow:stepArguments` config section.
With `specflow:stepArguments:convertToParameters` set to `true` the following table arguments will be represented as parameters:
* one row tables
* two column tables with the headers matching both `specflow:stepArguments:paramNameRegex` and `specflow:stepArguments:paramValueRegex` regular expressions.

<table>
<th>SpecFlow</th>
<th>Allure</th>
<tr>
<td>

![](https://github.com/allure-framework/allure-csharp/blob/master/img/wiki-step-all.PNG)

</td>
<td>

![](https://github.com/allure-framework/allure-csharp/blob/master/img/allure-step-all.PNG)

</td>
</tr>
</table>

### Attachments
You can add attachments to an Allure report from your step bindings:
```csharp
using Allure.Commons;
...
AllureLifecycle.AddAttachment(path, "Attachment Title");
```