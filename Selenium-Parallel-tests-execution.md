Our framework supports **parallel test execution**, how to enable it in your test project depends on selected **Unit** framework:

### With Objectivity.Test.Automation.Tests.**NUnit** 
you have to add the attribute to the test classes _ParallelScope.Fixtures_ indicates that fixtures may be run in parallel with one another.

```csharp
namespace Objectivity.Test.Automation.Tests.NUnit.Tests
{
    using System.Collections.Generic;

    using global::NUnit.Framework;

    using Objectivity.Test.Automation.Common;
    using Objectivity.Test.Automation.Tests.NUnit.DataDriven;
    using Objectivity.Test.Automation.Tests.PageObjects.PageObjects.TheInternet;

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
namespace Objectivity.Test.Automation.Tests.NUnit.Tests
{
    using global::NUnit.Framework;

    using Objectivity.Test.Automation.Tests.PageObjects.PageObjects.TheInternet;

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

More info about [NUnit Framework Parallel Test Execution](https://github.com/nunit/dev/wiki/Framework-Parallel-Test-Execution). Please notice that currently only Fixtures may be run in parallel with NUnit 3.

### With Objectivity.Test.Automation.Tests.**MsTest** 
how set parallel test execution depends on Visual Studio version you using or test runner version. 
One of solution is to use _[RunSettings.runsettings](https://github.com/ObjectivityBSS/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.MsTest/Runsettings.runsettings)_ file. More details can be find [here](https://msdn.microsoft.com/en-us/library/jj635153.aspx) or here [how to run unit tests mstest in parallel](http://stackoverflow.com/questions/3917060/how-to-run-unit-tests-mstest-in-parallel).

```xml
<?xml version="1.0" encoding="UTF-8"?>
<RunSettings>
	<RunConfiguration>
    <MaxCpuCount>4</MaxCpuCount>
		<ResultsDirectory>.\</ResultsDirectory>
	 </RunConfiguration>
<!-- MSTest adapter -->
  <MSTest>
    <CaptureTraceOutput>false</CaptureTraceOutput>
    <DeleteDeploymentDirectoryAfterTestRunIsComplete>False</DeleteDeploymentDirectoryAfterTestRunIsComplete>
    <DeploymentEnabled>False</DeploymentEnabled>
<!--<SettingsFile>.\Testsettings.testsettings</SettingsFile>
    <ForcedLegacyMode>true</ForcedLegacyMode>-->
  </MSTest>
</RunSettings>
```

Please notice that Selenium **IEDriver** doesn't support test execution in parallel.