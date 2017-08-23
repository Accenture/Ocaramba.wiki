Our framework supports overriding browser profile preferences set in [DriverContext class](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Common/DriverContext.cs) or adding additional not included in our code and installing browser extensions. It can be done by adding settings in FirefoxPreferences and FirefoxExtensions or ChromePreferences and ChromeExtensions sections of [App.config](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.NUnit/App.config) file. 

```xml
<?xml version="1.0" encoding="utf-8"?>
...
  <FirefoxPreferences>
    <add key="PreferenceToBeOverride" value="NewValue" />
  </FirefoxPreferences>
  <FirefoxExtensions>
    <add key="FirefoxPluginName.xpi" value=""/>
  </FirefoxExtensions>
  <ChromePreferences>
    <add key="PreferenceToBeOverride" value="NewValue" />
  </ChromePreferences>
  <ChromeExtensions>
    <add key="ChromePluginName.crx" value=""/>
  </ChromeExtensions>
</configuration>
```


To start e.g. FireFox with FireBug extension copy firebug-x.x.x-fx.xpi file to _bin_ folder of your project and add this section to your _App.config_ file
```xml
  <FirefoxExtensions>
    <add key="firebug-2.0.19-fx.xpi" value=""/>
  </FirefoxExtensions>
```
To overwrite any Firefox preferences or add new one add this section to your _App.config_ file
```xml
 <FirefoxPreferences>
    <add key="network.automatic-ntlm-auth.trusted-uris" value="servername1,servername2" />
  </FirefoxPreferences>
```

In order to start FireFox with default firefox profile edit following section in  your _App.config_ file, set proper path to FireFox default profile.

```xml
<!--Use default firefox profile?-->
<add key="UseDefaultFirefoxProfile" value="true"/>
<add key="PathToFirefoxProfile" value="C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles"/>
