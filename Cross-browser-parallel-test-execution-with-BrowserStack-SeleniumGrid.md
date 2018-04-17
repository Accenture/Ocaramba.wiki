Running test in parallel on different browsers at the same time is possible with [Selenium Grid , [TestingBot](https://testingbot.com/builds/6c99f8b7ca2f26bce10eda33fb54d14d?auth=5aa956b811a0824f120d2eb984a671a2) or e.g BrowserStack ](https://github.com/ObjectivityLtd/Test.Automation/wiki/Selenium-Grid-support)

Sample [test case](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.BrowserStackCrossBrowser/Tests/HerokuappTestsNUnit.cs): 
```csharp
namespace Objectivity.Test.Automation.Tests.NUnit.Tests
{
    using System.Collections.Generic;
    using Automation.Tests.PageObjects.PageObjects.TheInternet;
    using Common;
    using global::NUnit.Framework;

    [TestFixture("Chrome")]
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

Modify [ProjectTestBase class](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.BrowserStackCrossBrowser/ProjectTestBase.cs) to read browsers parameters from App.config section group "environments" for parallel tests:
```csharp
namespace Objectivity.Test.Automation.Tests.NUnit
{
    using System;
    using System.Collections.Specialized;
    using System.Configuration;
    using System.Globalization;
    using Common;
    using Common.Logger;
    using global::NUnit.Framework;
    using global::NUnit.Framework.Interfaces;
    using NLog;

    /// <summary>
    /// The base class for all tests <see href="https://github.com/ObjectivityLtd/Test.Automation/wiki/ProjectTestBase-class">More details on wiki</see>
    /// </summary>
    public class ProjectTestBase : TestBase
    {
        ...
        private string environment;

        public ProjectTestBase(string environment)
        {
            this.environment = environment;
            this.driverContext.CapabilitiesSet += this.DriverContext_CapabilitiesSet;
        }
        
        ...
 
        private void DriverContext_CapabilitiesSet(object sender, CapabilitiesSetEventArgs args)
        {
            if (args == null || args.Capabilities == null)
            {
                throw new ArgumentNullException();
            }

            var settings = ConfigurationManager.GetSection("environments/" + this.environment) as NameValueCollection;

            // if there are any settings
            if (settings != null)
             {
                 // loop through all of them
                 foreach (string key in settings.AllKeys)
                 {
                      Logger.Trace(CultureInfo.CurrentCulture, "Adding driver capability {0}", key);
                      args.Capabilities.SetCapability(key, settings[key]);
                  }
             }
        }
    }
}

```
Add section group "environments" in [App.config](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.BrowserStackCrossBrowser/App.config). Set "browser" value to "RemoteWebDriver" and "DriverCapabilities" value to "BrowserStack". Set "RemoteWebDriverHub" value to "http://localhost:4444/wd/hub" to use your own Selenium Grid server instead of BrowserStack:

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
    </sectionGroup>
 <appSettings>
...
    <add key="browser" value="RemoteWebDriver"/>
    <add key="RemoteWebDriverHub" value="http://hub-cloud.browserstack.com/wd/hub"/>
    <add key="DriverCapabilities" value="BrowserStack"/>
  </appSettings>
...
  <DriverCapabilities>
    <add key="browserstack.user" value=""/>
    <add key="browserstack.key" value=""/>
    <add key="project" value="Test.Automation"/>
    <add key="browserstack.debug" value="true" />
    <add key="build" value="Objectivity.Test.Automation.Tests.BrowserStackCrossBrowser" />
  </DriverCapabilities>
  <environments>
    <Chrome>
      <add key="browser" value="chrome" />
      <add key="os" value="Windows"/>
      <add key="os_version" value="10"/>
      <add key="name" value="parallel_test" />
    </Chrome>
    <Firefox>
      <add key="browser" value="firefox" />
      <add key="os" value="Windows"/>
      <add key="os_version" value="10"/>
      <add key="name" value="parallel_test" />
    </Firefox>
    <Safari>
      <add key="browser" value="safari" />
      <add key="os" value="OS X"/>
      <add key="os_version" value="High Sierra"/>
      <add key="name" value="parallel_test" />
    </Safari>
    <Edge>
    <add key="browser" value="edge" />
      <add key="os" value="Windows"/>
      <add key="os_version" value="10"/>
      <add key="name" value="parallel_test" />
    </Edge>
    <IE>
      <add key="browser" value="IE" />
      <add key="os" value="Windows"/>
      <add key="os_version" value="10"/>
      <add key="name" value="parallel_test" />
    </IE>
  </environments>
<startup><supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5"/></startup></configuration>
```

You can also execute tests in parallel on one browser and repeat it for different browsers. Here you can found [Update App.config](Update-App.config-file-before-test-execution) instruction how App.config file can be modified by powershell script.