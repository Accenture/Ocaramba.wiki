For [SeleniumGrid](https://github.com/SeleniumHQ/selenium/wiki/Grid2), [SauceLab](https://saucelabs.com/), [TestingBot](https://testingbot.com/) and [Browserstack](https://www.browserstack.com/) support  set _RemoteWebDriver_ as a browser, _DriverCapabilities_ and _RemoteWebDriverHub_ in App.config file.

```xml
    <add key="browser" value="RemoteWebDriver" />
    <add key="DriverCapabilities" value="Firefox" />
    <add key="RemoteWebDriverHub" value="http://localhost:4444/wd/hub" />
```

to start Selenium Grid hub and nodes follow the [instructions](https://github.com/SeleniumHQ/selenium/wiki/Grid2) 

You can set any additional DriverCapabilities in app.config, section _DriverCapabilities_. There you can define what kind capabilties you want to add. Example:

```xml
<DriverCapabilities>
  <add key="browserstack.user" value="USERNAME"/>
  <add key="browserstack.key" value="ACCESS_KEY"/>
 </DriverCapabilities>
```

You can run tests on [BrowserStack](https://www.browserstack.com) by setting e.g.
```xml
    <add key="browser" value="RemoteWebDriver" />
    <add key="DriverCapabilities" value="Firefox" />
    <add key="RemoteWebDriverHub" value="http://hub-cloud.browserstack.com/wd/hub" />
<DriverCapabilities>
  <add key="browserstack.user" value="USERNAME"/>
  <add key="browserstack.key" value="ACCESS_KEY"/>
 </DriverCapabilities>
```

More details [here](Cross-browser-parallel-test-execution-with-SeleniumGrid-or-testing-Cloud-Providers)