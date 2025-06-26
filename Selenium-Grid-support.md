For [SeleniumGrid](https://github.com/SeleniumHQ/selenium/wiki/Grid2), [SauceLab](https://saucelabs.com/), [TestingBot](https://testingbot.com/) and [Browserstack](https://www.browserstack.com/) support set _RemoteWebDriver_ as a browser, _DriverCapabilities_ and _RemoteWebDriverHub_ in App.config file.

```json
    "browser" :"RemoteWebDriver" ,
    "DriverCapabilities" :"Firefox" ,
    "RemoteWebDriverHub" :"http://localhost:4444/wd/hub" ,
```

to start Selenium Grid hub and nodes follow the [instructions](https://github.com/SeleniumHQ/selenium/wiki/Grid2), more details [here](Downloading-and-running-Selenium-Grid-with-Powershell)

You can set any additional DriverCapabilities in app.config, section _DriverCapabilities_. There you can define what kind capabilties you want to add. Example:

```json
"DriverCapabilities": {
    "project" :"Test.Automation",
    "browserstack.debug" :true ,
    "build" :"Objectivity.Test.Automation.Tests.CloudProviderCrossBrowser" ,
    "browserstack.networkLogs" :true ,
    "browserstack.local" : false,
    "extendedDebugging" : true,
 },
```

You can run tests on [BrowserStack](https://www.browserstack.com) by setting e.g.

```json
    "browser" :"RemoteWebDriver" ,
    "DriverCapabilities" :"Firefox" ,
    "RemoteWebDriverHub" :"http://user:key@hub-cloud.browserstack.com/wd/hub" ,

```

More details [here](Cross-browser-parallel-test-execution-with-SeleniumGrid-or-testing-Cloud-Providers)
or use docker compose [docker-compose.yml](https://github.com/Accenture/Ocaramba/blob/master/Ocaramba.Tests.NUnit/docker-compose.yml)
