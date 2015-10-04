
To get started using **Objectivity Test Framework** you can use one of example subprojects and modify it according to your needs (1) or create new class library project in Visual Studio and install Objectivity.Test.Automation.Common as nuget package (2).

### 1. Change one of example project

*     Objectivity.Test.Automation.Features for Specflow
*     Objectivity.Test.Automation.MsTests for MSTest
*     Objectivity.Test.Automation.NunitTests for NUnit

You can also replace framework Objectivity.Test.Automation.Common source code by removing it from solution in Visual Studio and installing as a nuget package, instruction how to do that you can find in (2.2).

### 2. Create project in Visual Studio 

2.1  Create a new class library project in Visual Studio

2.2 Install all necessary libraries including unit tests, Objectivity.Test.Automation.Common and any **Selenium WebDriver**. 

In this tutorial we will install [NUnit](https://www.nuget.org/packages/NUnit/2.6.4), [NUnitTestAdapter](https://www.nuget.org/packages/NUnitTestAdapter/), [Selenium WebDriver](https://www.nuget.org/packages/Selenium.WebDriver/), [NLog](https://www.nuget.org/packages/NLog/) for logging and [Objectivity.Test.Automation.Common](https://www.nuget.org/packages/Objectivity.Test.Automation.Common/).
You can do this by selecting the packages via the _Tools>NuGet Package Manager>Manage NuGet Packages for Solution_ dialog or run the following commands in the Package Manager Console:

```
PM> Install-Package NUnit -Version 2.6.4
PM> Install-Package NUnitTestAdapter
PM> Install-Package Selenium.WebDriver
PM> Install-Package NLog 
PM> Install-Package Objectivity.Test.Automation.Common
```
2.3 Add to your project _App.config_ file by selecting in Visual Studio _Add>New Item>Application Configuration File_
```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <configSections>
    <section name="nlog"
             type="NLog.Config.ConfigSectionHandler, NLog"/>
  </configSections>
  <appSettings>
    <!--mandatory keys-->
    <add key="protocol" value="http" />
    <add key="host" value="msdn.microsoft.com" />
    <add key="url" value="/en-gb/default.aspx" />
    <!--<add key="browser" value="Chrome" />-->
    <!--<add key="browser" value="InternetExplorer" />-->
    <add key="browser" value="Firefox" />
    <add key="longTimeout" value="30" />
    <add key="mediumTimeout" value="10" />
    <add key="shortTimeout" value="3" />
    <add key="username" value="null" />
    <add key="password" value="null" />
    <add key="TestFolder" value="TestFolder"/>
    <add key="FullDesktopScreenShotEnabled" value="true"/>
    <add key="SeleniumScreenShotEnabled" value="true"/>
    <add key="GetPageSourceEnabled" value="true"/>
    <add key="DataDrivenFile" value="DataDriven\DataDriven.xml" />
  </appSettings>
  <nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="http://www.nlog-project.org/schemas/NLog.xsd NLog.xsd"
      autoReload="true"
      throwExceptions="false"
      internalLogLevel="Off" internalLogFile="c:\temp\nlog-internal.log" >
    <targets>
      <target name="logfile" xsi:type="File" fileName="file.log" layout="${longdate}|${level}|${logger}|${message}" />
      <target name="console" xsi:type="ColoredConsole" layout="${longdate}|${level}|${logger}|${message}"/>
    </targets>
    <rules>
      <logger name="*" minlevel="Trace" writeTo="logfile" />
      <logger name="*" minlevel="Debug" writeTo="console" />
    </rules>
  </nlog>
</configuration>
```