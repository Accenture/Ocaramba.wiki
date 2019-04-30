For [SeleniumGrid](https://github.com/SeleniumHQ/selenium/wiki/Grid2), [SauceLab](https://saucelabs.com/), [TestingBot](https://testingbot.com/) and [Browserstack](https://www.browserstack.com/) support  set _RemoteWebDriver_ as a browser, _DriverCapabilities_ and _RemoteWebDriverHub_ in App.config file.

```xml
    <add key="browser" value="RemoteWebDriver" />
    <add key="DriverCapabilities" value="Firefox" />
    <add key="RemoteWebDriverHub" value="http://localhost:4444/wd/hub" />
```

to start Selenium Grid hub and nodes follow the [instructions](https://github.com/SeleniumHQ/selenium/wiki/Grid2), more details [here](Downloading-and-running-Selenium-Grid-with-Powershell) 

You can set any additional DriverCapabilities in app.config, section _DriverCapabilities_. There you can define what kind capabilties you want to add. Example:

```xml
<DriverCapabilities>
    <add key="project" value="Test.Automation"/>
    <add key="browserstack.debug" value="true" />
    <add key="build" value="Objectivity.Test.Automation.Tests.CloudProviderCrossBrowser" />
    <add key="browserstack.networkLogs" value="true" />
    <add key="browserstack.local" value="false" />
    <!-->saucelabs Settings/-->
    <add key="extendedDebugging" value="true"/>
 </DriverCapabilities>
```

You can run tests on [BrowserStack](https://www.browserstack.com) by setting e.g.
```xml
    <add key="browser" value="RemoteWebDriver" />
    <add key="DriverCapabilities" value="Firefox" />
    <add key="RemoteWebDriverHub" value="http://user:key@hub-cloud.browserstack.com/wd/hub" />
<DriverCapabilities>
 </DriverCapabilities>
```

More details [here](Cross-browser-parallel-test-execution-with-SeleniumGrid-or-testing-Cloud-Providers)