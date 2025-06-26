Appsettings.json (appsettings.Linux.json if environment variable ASPNETCORE_ENVIRONMENT is set to "Linux") file should be added as a content to your project during when using Ocaramba templates. Each of setting from that file is also available in your test project by using properties from [**BaseConfiguration**](http://objectivityltd.github.io/Ocaramba/html/f7e1a1aa-16cb-0fd0-5d4a-717c338e1740.htm) class.

```csharp
 this.Driver.IsElementPresent(this.downloadPageHeader, BaseConfiguration.ShortTimeout);
```

Change settings stored in App.config to target your application under tests.

Set proper `"appSettings": {"protocol": "http"` or ` "appSettings": {"protocol": "https"`, and name of server` "host": "the-internet.herokuapp.com",`, optionally `"url": "\home",`. Choose the browser for test execution `"browser": "Chrome"`.

```json
{
  "appSettings": {
    "protocol": "http",
    "host": "the-internet.herokuapp.com",
    "browser": "Chrome",
    "url": ""
  }
}
```

Option FirefoxUseLegacyImplementation set as false in all App.config files, for Firefox 47 and lower set it to true, more details [here](http://stackoverflow.com/questions/38916650/what-are-the-benefits-of-using-marionette-firefoxdriver-instead-of-the-old-selen/)

```json
"FirefoxUseLegacyImplementation": "false"
```

If you want to pass path to Firefox browser e.g. [FirefoxPortable](http://portableapps.com/apps/internet/firefox_portable) set Firefox as a browser and set proper _FireFoxBrowserExecutableLocation_ full path e.g. _C:\FirefoxPortable\FirefoxPortable.exe_.

```json
     "browser": "Firefox",
     "FireFoxBrowserExecutableLocation":"C:\FirefoxPortable\FirefoxPortable.exe"
```

If you want to pass full path to the directory containing geckodriver.exe set proper _PathToFirefoxDriverDirectory_ full directory path e.g. _C:\GeckoDriver_.

```json
    "PathToFirefoxDriverDirectory": "C:\GeckoDriver"
```

If you selected _RemoteWebDriver_ for Selenium Grid support as a browser set also _DriverCapabilities_ and _RemoteWebDriverHub_.

```json
    "browser":"RemoteWebDriver",
    "DriverCapabilities" :"Firefox",
    "RemoteWebDriverHub" :"http://localhost:4444/wd/hub"
```

more details [here](Selenium-Grid-support)

Uncomment proxy setting if you are going to use your tests with other tools like e.g. [ZAP](https://www.owasp.org/index.php/ZAP)

```json
    "proxy" :"127.0.0.1:9999"
```

As of version 3.1.17, there are new options for proxy:
If you want to use one adress for all proxy types you can still use above line other wise using setting bellow is recommended.

```json
    "httpProxy" :"127.0.0.1:9999" ,
    "ftpProxy" :"127.0.0.1:9999" ,
    "sslProxy" :"127.0.0.1:9999" ,
    "socksproxy" :"127.0.0.1:9999"
```

_Note_ if both proxy and one of the specific proxies are uncommented value from specific proxy takes priority.

_Note_ that Safari Webdriver doesn't support proxy.

Set timeouts to better fit performance of your web application under tests.

```json
    "longTimeout" :"30" ,
    "mediumTimeout" :"10" ,
    "shortTimeout" :"3"
```

In case of using remote webdriver there is an opiton to control it's time out:

```json
    "remoteTimeout" :"300"
```

All timeout values are provided in seconds.

Click on links to find more details about settings for [taking screen shots: full desktop, selenium, page source saving](https://github.com/ObjectivityLtd/Ocaramba/wiki/Screen-shots:-full-desktop,-selenium.-PageSource-saving) and [downloading files](https://github.com/ObjectivityLtd/Ocaramba/wiki/Downloading%20files).

```json
    <!--Downloaded files, screenshots and page source location-->
    "UseCurrentDirectory" :"true",
    "DownloadFolder" :"\TestOutput",
    "ScreenShotFolder" :"\TestOutput",
    "PageSourceFolder" :"\TestOutput",
    "SeleniumScreenShotEnabled" :"true",
    "GetPageSourceEnabled" :"true"
```

Set PathToFirefoxProfile if you want to use default FireFox profile instead of creating new one.

```json
    "PathToFirefoxProfile" :"C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles"
```

Set SynchronizationWithAngularEnabled to true if you want to enable synchronization with AngularJS.

```json
"SynchronizationWithAngularEnabled" :"true"
```

Description about nlog section can be found [here](https://github.com/ObjectivityLtd/Ocaramba/wiki/Logging).

Description about FirefoxPreferences, FirefoxExtensions and ChromePreferences, ChromeExtensions sections can be found [here](https://github.com/ObjectivityLtd/Ocaramba/wiki/Override%20browser%20profile%20preferences,%20install%20browser%20extensions).

The _DataDrivenFile_ setting in needed only in Ocaramba.NUnit, more details [here](https://github.com/ObjectivityLtd/Ocaramba/wiki/DataDriven-tests-from-json-files).

You can add new settings to App.config file and make them available in your test project by implementing similar methods in e.g. ProjectBaseConfiguration class.

```csharp
    using System;
    using System.Configuration;
    using System.Globalization;

    public static class ProjectBaseConfiguration
    {
        public static bool MyNewBoolSetting
        {
            get
            {
                if (string.IsNullOrEmpty(ConfigurationManager.AppSettings["MyNewBoolSetting"]))
                {
                    return false;
                }

                if (ConfigurationManager.AppSettings["MyNewBoolSetting"].ToLower(CultureInfo.CurrentCulture).Equals("true"))
                {
                    return true;
                }

                return false;
            }
        }

        public static string MyNewStringSetting
        {
            get { return ConfigurationManager.AppSettings["MyNewStringSetting"]; }
        }

        public static double MyNewDoubleSetting
        {
            get { return Convert.ToDouble(ConfigurationManager.AppSettings["MyNewDoubleSetting"], CultureInfo.CurrentCulture); }
        }
```

You can update App.config file by powershell script before test execution, more details [here](https://github.com/ObjectivityLtd/Ocaramba/wiki/Update-App.config-file-before-test-execution)

Full content of _[appSettings](https://github.com/Accenture/Ocaramba/blob/master/Ocaramba.Tests.CloudProviderCrossBrowser/appsettings.json)_ file.

```json
{
  "appSettings": {
    "protocol": "http",
    "host": "the-internet.herokuapp.com",
    "browser": "RemoteWebDriver",
    "url": "",
    "PathToChromeDriverDirectory": "",
    "PathToFirefoxDriverDirectory": "",
    "PathToInternetExplorerDriverDirectory": "",
    "ChromeBrowserExecutableLocation": "",
    "FireFoxBrowserExecutableLocation": "",
    "FirefoxUseLegacyImplementation": "false",
    "PathToFirefoxProfile": "",
    "RemoteWebDriverHub": "http://localhost:4444/wd/hub",
    "DriverCapabilities": "CloudProvider",
    "longTimeout": "30",
    "mediumTimeout": "10",
    "shortTimeout": "3",
    "ImplicitlyWaitMilliseconds": "200",
    "username": "admin",
    "password": "admin",
    "UseCurrentDirectory": "true",
    "DownloadFolder": "TestOutput",
    "ScreenShotFolder": "TestOutput",
    "PageSourceFolder": "TestOutput",
    "SeleniumScreenShotEnabled": "true",
    "GetPageSourceEnabled": "true",
    "JavaScriptErrorLogging": "false",
    "JavaScriptErrorTypes": "SyntaxError,EvalError,ReferenceError,RangeError,TypeError,URIError,Refused to display,Internal Server Error,Cannot read property",
    "EnableEventFiringWebDriver": "false",
    "DataDrivenFile": "DataDriven\\DataDriven.xml",
    "DataDrivenFileXlsx": "DataDriven\\DataDriven.xlsx"
  },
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
  "FirefoxPreferences": {},
  "FirefoxExtensions": {},
  "FirefoxArguments": {},
  "ChromePreferences": {},
  "ChromeExtensions": {},
  "ChromeArguments": {},
  "InternetExplorerPreferences": {}
}
```
