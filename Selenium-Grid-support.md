For Selenium Grid support  set _RemoteWebDriver_ as a browser, _DriverCapabilities_ and _RemoteWebDriverHub_ in App.config file.

```xml
    <add key="browser" value="RemoteWebDriver" />
    <add key="DriverCapabilities" value="Firefox" />
    <add key="RemoteWebDriverHub" value="http://localhost:4444/wd/hub" />
```

to start Selenium Grid hub and nodes follow the [instructions](https://github.com/SeleniumHQ/selenium/wiki/Grid2) 