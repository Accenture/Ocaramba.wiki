In case of test **failure** our framework supports taking the screenshots:
* browser screen shots
* full desktop screen shots
* and saving page source

both screen shots and page source saving can be enabled in app.config file by setting FullDesktopScreenShotEnabled and SeleniumScreenShotEnabled or GetPageSourceEnabled flags to true.

```xml
<?xml version="1.0" encoding="utf-8"?>
...
    <!--Screenshots and logging-->
    <add key="FullDesktopScreenShotEnabled" value="true"/>
    <add key="SeleniumScreenShotEnabled" value="true"/>
    <add key="GetPageSourceEnabled" value="true"/>
...
</configuration>
```
You can also set the folder where the screenshot or page source will be save:
* by setting flag **UseCurrentDirectory** to **true**, the location will be the subfolder of the folder with you test project library (relative path).

```xml
<?xml version="1.0" encoding="utf-8"?>
...
    <!--Downloaded files, screenshots and page source location-->
    <add key="UseCurrentDirectory" value="true"/>
    <add key="ScreenShotFolder" value="\TestOutput"/>
    <add key="PageSourceFolder" value="\TestOutput"/>
...
</configuration>
```
* you can set flag **UseCurrentDirectory** to false and set **ScreenShotFolder** and **PageSourceFolder** folder to absolute path
```xml
<?xml version="1.0" encoding="utf-8"?>
...
    <!--Downloaded files, screenshots and page source location-->
    <add key="UseCurrentDirectory" value="false"/>
    <add key="ScreenShotFolder" value="c:\Tests\TestOutput"/>
    <add key="PageSourceFolder" value="c:\Tests\TestOutput"/>
...
```

With MsTest unit tests additionally you have to use  a *.runsettings file or *.testsettings. More details [here](https://github.com/ObjectivityBSS/Test.Automation/wiki/MsTest-.runsettings-.testsettings).