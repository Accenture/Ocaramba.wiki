The framework is specifically designed to support parallel test execution. It allows tests to run in parallel within a single browser instance, depending on the capabilities of the chosen unit testing framework. Additionally, it supports running tests across multiple browsers simultaneously, for example by using Selenium Grid.

### With Ocaramba.Tests.**NUnit**

To enable parallel execution of test fixtures, you need to add the ParallelScope.Fixtures attribute to your test classes. This attribute allows fixtures to run concurrently with one another. For parallel execution to take effect, you must have at least two distinct test classes marked with ParallelScope.Fixtures. Additionally, the tests within each class must be independent and must not interfere with each other when executed in parallel.
The number of tests that can run in parallel from features is also limited by the number of CPU cores available on your machine. More cores allow more tests from features to execute simultaneously.

```csharp
namespace Ocaramba.Tests.NUnit.Tests
{
    using System.Collections.Generic;

    using global::NUnit.Framework;

    using Ocaramba;
    using Ocaramba.Tests.NUnit.DataDriven;
    using Ocaramba.Tests.PageObjects.PageObjects.TheInternet;

    [TestFixture]
    [Parallelizable(ParallelScope.Fixtures)]
    public class HerokuappTestsNUnit : ProjectTestBase
    {
        [Test]
        public void BasicAuthTest()
        {
            var basicAuthPage =
                new InternetPage(this.DriverContext).OpenHomePageWithUserCredentials().GoToBasicAuthPage();

            Verify.That(
                this.DriverContext,
                () =>
                Assert.AreEqual(
                    "Congratulations! You must have the proper credentials.",
                    basicAuthPage.GetCongratulationsInfo));
        }
    }
}
```

```csharp
namespace Ocaramba.Tests.NUnit.Tests
{
    using global::NUnit.Framework;

    using Ocaramba.Tests.PageObjects.PageObjects.TheInternet;

    [TestFixture]
    [Parallelizable(ParallelScope.Fixtures)]
    public class JavaScriptAlertsTestsNUnit : ProjectTestBase
    {
        [Test]
        public void ClickJsAlertTest()
        {
            var internetPage = new InternetPage(this.DriverContext).OpenHomePage();
            var jsAlertsPage = internetPage.GoToJavaScriptAlerts();
            jsAlertsPage.OpenJsAlert();
            jsAlertsPage.AcceptAlert();
            Assert.AreEqual("You successfuly clicked an alert", jsAlertsPage.ResultText);
        }
    }
}
```
<img alt="image" src="https://github.com/user-attachments/assets/f87bbee8-ed45-4cef-bbe8-67f70720ece6" />

More info about [NUnit Framework Parallel Test Execution](https://docs.nunit.org/articles/nunit/technical-notes/usage/Framework-Parallel-Test-Execution.html). Please notice that currently also methods may be run in parallel with NUnit 3, more details [here](https://docs.nunit.org/articles/nunit/writing-tests/attributes/parallelizable.html).

### With Ocaramba.Tests.**MsTest**

how set parallel test execution depends on Visual Studio version you using or test runner version.
More details can be found here [MsTest .runsettings .testsettings](https://github.com/ObjectivityLtd/Ocaramba/wiki/MsTest-.runsettings-.testsettings).

Please notice that Selenium **IEDriver** doesn't support test execution in parallel.

### Running tests in parallel on different browsers
at the same time is possible with [Selenium Grid or e.g BrowserStack ](https://github.com/ObjectivityLtd/Ocaramba/wiki/Selenium-Grid-support). More details [here](Cross-browser-parallel-test-execution-with-BrowserStack%5CSeleniumGrid/)

### Running test in parallel in CI/CD 
Using dotnet vstest with /Parallel Flag. The most common way to run tests in parallel is using the /Parallel flag with the dotnet vstest command:
```
dotnet vstest .\Ocaramba.Tests.NUnit\bin\Release\net8.0\Ocaramba.Tests.NUnit.dll /TestCaseFilter:"(TestCategory=Grid)" /Parallel /Logger:"trx;LogFileName=Ocaramba.Tests.EdgeChrominum.xml"
```
