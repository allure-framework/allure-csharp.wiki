Currently supports [SpecFlow](http://specflow.org/) 2.1 and 2.2.

Please use corresponding NuGet package version.
### Installation
Make sure your test project target framework is 4.6.2 or higher.

Install the latest version of [Specflow.Allure](https://www.nuget.org/packages/SpecFlow.Allure) nuget package.
### Usage
Just run your SpecFlow scenarios and use `allure-results` folder to generate Allure report.
### Attachments
```csharp
using Allure.Commons;
...
AllureLifecycle.AddAttachment(path, "Attachment Title");
```