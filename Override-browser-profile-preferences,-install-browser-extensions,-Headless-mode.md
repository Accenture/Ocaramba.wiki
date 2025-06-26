Our framework supports overriding browser profile preferences set in [DriverContext class](https://github.com/ObjectivityLtd/Ocaramba/blob/master/Ocaramba/DriverContext.cs) or adding additional not included in our code, passing arguments to browsers and installing browser extensions. It can be done by adding settings in FirefoxPreferences, FirefoxArguments and FirefoxExtensions or ChromePreferences, ChromeArguments and ChromeExtensions sections of [appsettings.json](https://github.com/Accenture/Ocaramba/blob/master/Ocaramba.Tests.NUnit/appsettings.Linux.jsonn) file.

```json
...
"ChromeArguments": {
    "headless": "",
    "no-sandbox": "",
    "disable-dev-shm-usage": "",
    "whitelisted-ips": ""
  },
```

To pass arguments to Chrome browser to e.g. start in headless mode add this section to your _App.config_ file

```json
  "ChromeArguments" {
    "headless" :"",
    }
```

To start e.g. FireFox with FireBug extension copy firebug-x.x.x-fx.xpi file to _bin_ folder of your project and add this section to your _App.config_ file

```json
"FirefoxExtensions"{
    "firebug-2.0.19-fx.xpi" :"",
  }
```

To overwrite any e.g. Firefox preferences or add new one add this section to your _App.config_ file

```json
 "FirefoxPreferences"{
    "network.automatic-ntlm-auth.trusted-uris" :"servername1,servername2" ,
  }
```

With the InternetExplorer you can only override EnsureCleanSession and IgnoreZoomLevel preferences, by default both are set to true in DriverContext class.

In order to start FireFox with default firefox profile edit following section in your _App.config_ file, set proper path to FireFox default profile.

```json
"UseDefaultFirefoxProfile" :true,
"PathToFirefoxProfile" :"C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles",
```
