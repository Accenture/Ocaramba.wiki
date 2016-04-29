In case of test failure our framework supports taking the screenshots:
* browser screen shots
* full desktop screen shots

both screen shots can be enabled in app.config file by setting FullDesktopScreenShotEnabled and SeleniumScreenShotEnabled flags to true.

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
You can also set the folder where the screenshot will be save:
* by setting flag UseCurrentDirectory to true, the folder will be the subfolder of the folder with you test project library (relative path).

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
* you can set flag UseCurrentDirectory to false and set ScreenShotFolder folder to absolute path
```xml
...
    <add key="ScreenShotFolder" value="c:\Tests\TestOutput"/>
```