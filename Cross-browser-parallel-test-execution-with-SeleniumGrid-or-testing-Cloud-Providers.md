Running test in parallel on different browsers at the same time is possible with [Selenium Grid](https://github.com/ObjectivityLtd/Ocaramba/wiki/Selenium-Grid-support), [BrowserStack](https://www.browserstack.com), [TestingBot](https://testingbot.com/) or e.g [SauceLabs](https://saucelabs.com/)  

Sample [test case](https://github.com/ObjectivityLtd/Ocaramba/blob/master/Ocaramba.Tests.CloudProviderCrossBrowser/Tests/HerokuappTestsNUnit.cs): 
```csharp
namespace Ocaramba.Tests.NUnit.Tests
{
    using System.Collections.Generic;
    using Automation.Tests.PageObjects.PageObjects.TheInternet;
    using Common;
    using global::NUnit.Framework;

    [TestFixture("ChromeWindows")]
    [TestFixture("Android")]
    [TestFixture("Iphone")]
    [TestFixture("FirefoxWindows")]
    [TestFixture("SafariMac")]
    [TestFixture("EdgeWindows")]
    [TestFixture("IEWindows")]
    [Parallelizable(ParallelScope.Fixtures)]
    public class HerokuappTestsNUnit : ProjectTestBase
    {
        public HerokuappTestsNUnit(string environment)
            : base(environment)
        {
        }

        [Test]
        public void ContextMenuTest()
        {
            const string H3Value = "Context Menu";
            var browser = BaseConfiguration.TestBrowser;
            if (browser.Equals(BrowserType.Firefox))
            {
                var contextMenuPage = new InternetPage(this.DriverContext)
                    .OpenHomePage()
                    .GoToContextMenuPage()
                    .SelectTheInternetOptionFromContextMenu();

                Assert.AreEqual("You selected a context menu", contextMenuPage.JavaScriptText);
                Assert.True(contextMenuPage.ConfirmJavaScript().IsH3ElementEqualsToExpected(H3Value), "h3 element is not equal to expected {0}", H3Value);
            }
        }

        [Test]
        public void SlowResourcesTest()
        {
            int timeout = 35;
            new InternetPage(this.DriverContext)
                .OpenHomePage()
                .GoToSlowResources()
                .WaitForIt(timeout);
        }
    }
}
```


Add section group "environments" in [appsettings.json](https://github.com/Accenture/Ocaramba/blob/master/Ocaramba.Tests.CloudProviderCrossBrowser/appsettings.json). Set "browser" value to "RemoteWebDriver" and "DriverCapabilities" value to "CloudProvider". Set "RemoteWebDriverHub" value to "http://localhost:4444/wd/hub" to use your own Selenium Grid server instead of e.g. SauceLabs:

```json
"DriverCapabilities": {
    "projectName": "Ocaramba",
    "debug": "true",
    "buildName": "Ocaramba.Tests.CloudProviderCrossBrowser",
    "networkLogs": "true",
    "local": "false"
  },
  "environments": {
    "ChromeWindows": {
      "browser": "Chrome",
      "os": "Windows",
      "osVersion": "10",
      "sessionName": "parallel_test"
    },

    "EdgeChromiumWindows": {
      "browser": "Edge",
      "os": "Windows",
      "osVersion": "10",
      "sessionName": "parallel_test"
    },
    "FirefoxWindows": {
      "browser": "firefox",
      "os": "Windows",
      "osVersion": "10",
      "sessionName": "parallel_test"
    }
  },
```
Add this constructor to [ProjectTestBase](https://github.com/ObjectivityLtd/Ocaramba/blob/master/Ocaramba.Tests.CloudProviderCrossBrowser/ProjectTestBase.cs) class.
```csharp
namespace Ocaramba.Tests.NUnit.Tests
{
            public class ProjectTestBase : TestBase
    {
        private static readonly Logger Logger = LogManager.GetCurrentClassLogger();

        private readonly DriverContext
            driverContext = new DriverContext();

        public ProjectTestBase(string environment)
        {
            Logger.Info(CultureInfo.CurrentCulture, "environment {0}", environment);

            this.DriverContext.CrossBrowserEnvironment = environment;
        }
}
```
For BrowserStack check out that subproject [BrowserStack](https://github.com/Accenture/Ocaramba/tree/master/Ocaramba.Tests.BrowserStack)

You can also execute tests in parallel on one browser and repeat it for different browsers. Here you can found [Update App.config](Update-App.config-file-before-test-execution) instruction how App.config file can be modified by powershell script.