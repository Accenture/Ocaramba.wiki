Running test in parallel on different browsers at the same time is possible with [Selenium Grid](https://github.com/ObjectivityLtd/Test.Automation/wiki/Selenium-Grid-support), [BrowserStack](https://www.browserstack.com/automate/public-build/TmV0eWg4WElNTVBER2M2YWZSYVc2UjFCS2tJWjV4TUEwOFFpb0FXdGZVND0tLTJqRkVubVhnQWd2NHlISkFnMlBsM0E9PQ==--f3a8ace2e27c1ddf49487dd172e969dcacef037d), [TestingBot](https://testingbot.com/builds/6c99f8b7ca2f26bce10eda33fb54d14d?auth=5aa956b811a0824f120d2eb984a671a2) or e.g SauceLabs  

Sample [test case](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.CloudProviderCrossBrowser/Tests/HerokuappTestsNUnit.cs): 
```csharp
namespace Objectivity.Test.Automation.Tests.NUnit.Tests
{
    using System.Collections.Generic;
    using Automation.Tests.PageObjects.PageObjects.TheInternet;
    using Common;
    using global::NUnit.Framework;

    [TestFixture("Chrome")]
    [TestFixture("Android")]
    [TestFixture("Iphone")]
    [TestFixture("Firefox")]
    [TestFixture("Safari")]
    [TestFixture("Edge")]
    [TestFixture("IE")]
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


Add section group "environments" in [App.config](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.CloudProviderCrossBrowser/App.config). Set "browser" value to "RemoteWebDriver" and "DriverCapabilities" value to "CloudProvider". Set "RemoteWebDriverHub" value to "http://localhost:4444/wd/hub" to use your own Selenium Grid server instead of BrowserStack:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <configSections>
...
    <sectionGroup name="environments">
      <section name="Chrome" type="System.Configuration.NameValueSectionHandler" />
      <section name="Firefox" type="System.Configuration.NameValueSectionHandler" />
      <section name="Safari" type="System.Configuration.NameValueSectionHandler" />
      <section name="Edge" type="System.Configuration.NameValueSectionHandler" />
      <section name="IE" type="System.Configuration.NameValueSectionHandler" />
      <section name="Android" type="System.Configuration.NameValueSectionHandler" />
      <section name="Iphone" type="System.Configuration.NameValueSectionHandler" />
    </sectionGroup>
 <appSettings>
...
    <add key="RemoteWebDriverHub" value="http://localhost:4444/wd/hub"/>
    <!--<add key="RemoteWebDriverHub" value="http://user:key@hub-cloud.browserstack.com/wd/hub"/>-->
    <!--<add key="RemoteWebDriverHub" value="http://user:key@ondemand.saucelabs.com:80/wd/hub"/>-->
    <!--<add key="RemoteWebDriverHub" value="https://hub.testingbot.com/wd/hub/"/>-->
    <add key="DriverCapabilities" value="CloudProvider"/>
  </appSettings>
...
  <DriverCapabilities>
    <add key="browserstack.user" value=""/>
    <add key="browserstack.key" value=""/>
    <add key="project" value="Test.Automation"/>
    <add key="browserstack.debug" value="true" />
    <add key="build" value="Objectivity.Test.Automation.Tests.BrowserStackCrossBrowser" />
    <!--<add key="RemoteWebDriverHub" value="http://ondemand.saucelabs.com:80/wd/hub"/>-->
    <!--<add key="RemoteWebDriverHub" value="https://hub.testingbot.com/wd/hub/"/>-->
  <DriverCapabilities>
    <add key="project" value="Test.Automation"/>
    <add key="browserstack.debug" value="true" />
    <add key="build" value="Objectivity.Test.Automation.Tests.CloudProviderCrossBrowser" />
    <add key="browserstack.networkLogs" value="true" />
    <!-->saucelabs Settings/-->
    <add key="extendedDebugging" value="true"/>
  </DriverCapabilities>
  <environments>
    <Chrome>
      <add key="os" value="Windows"/>
      <add key="os_version" value="10"/>
      <add key="name" value="parallel_test" />
    </Chrome>
    <Firefox>
      <add key="os" value="Windows"/>
      <add key="os_version" value="10"/>
      <add key="name" value="parallel_test" />
    </Firefox>
    <Safari>
      <add key="os" value="OS X"/>
      <add key="os_version" value="High Sierra"/>
      <add key="name" value="parallel_test" />
      <!-->testingbot Settings/-->
      <add key="platform" value="HIGH-SIERRA" />
      <add key="version" value="11" />
    </Safari>
    <Edge>
      <add key="os" value="Windows"/>
      <add key="os_version" value="10"/>
      <add key="name" value="parallel_test" />
    </Edge>
    <IE>
      <add key="os" value="Windows"/>
      <add key="os_version" value="10"/>
      <add key="name" value="parallel_test" />
    </IE>
    <Android>
      <add key="device" value="Samsung Galaxy S8"/>
      <add key="realMobile" value="true"/>
      <add key="name" value="parallel_test" />
    </Android>
    <Iphone>
      <add key="device" value="iPhone 7"/>
      <add key="realMobile" value="true"/>
      <add key="name" value="parallel_test" />
    </Iphone>
  </environments>
<startup><supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5"/></startup></configuration>
```
Add this constructor to [ProjectTestBase](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.CloudProviderCrossBrowser/ProjectTestBase.cs) class.
```csharp
namespace Objectivity.Test.Automation.Tests.NUnit.Tests
{
            public class ProjectTestBase : TestBase
    {
        private static readonly Logger Logger = LogManager.GetCurrentClassLogger();

        private readonly DriverContext
            driverContext = new DriverContext();

        public ProjectTestBase(string environment)
        {
            BrowserType browserType;
            bool supportedBrowser = Enum.TryParse(environment, out browserType);
            Logger.Info(CultureInfo.CurrentCulture, "supportedBrowser {0} : {1}", supportedBrowser, browserType);

            if (supportedBrowser)
            {
                this.DriverContext.CrossBrowserEnvironment = browserType;
            }
        }
}
```


You can also execute tests in parallel on one browser and repeat it for different browsers. Here you can found [Update App.config](Update-App.config-file-before-test-execution) instruction how App.config file can be modified by powershell script.