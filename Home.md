<img align="left" src="https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Common.Documentation/icons/Objectivity_logo_avatar.png">
Objectivity.Test.Automation framework to automate tests using Selenium WebDriver in C#

[![Build status](https://ci.appveyor.com/api/projects/status/p8p3bndotyknv7rk/branch/master?svg=true)](https://ci.appveyor.com/project/ObjectivityAdminsTeam/test-automation/branch/master)
[![Build status](https://ci.appveyor.com/api/projects/status/p8p3bndotyknv7rk?svg=true)](https://ci.appveyor.com/project/ObjectivityAdminsTeam/test-automation)
[![Coverage Status](https://coveralls.io/repos/github/ObjectivityLtd/Test.Automation/badge.svg?branch=master)](https://coveralls.io/github/ObjectivityLtd/Test.Automation?branch=master)
[![AppVeyor tests](https://img.shields.io/appveyor/tests/ObjectivityAdminsTeam/test-automation.svg)](https://ci.appveyor.com/project/ObjectivityAdminsTeam/test-automation/build/tests)

Test Framework was designed in Objectivity to propose common way how people should create **Selenium WebDriver** tests:

Project API documentation can be found here: http://ObjectivityLtd.github.io/Test.Automation

### Install one of available nuget packages from nuget.org to use framework **in your test automation project**:

* **Objectivity.Test.Automation.Common.NUnit [![NuGet Badge](https://buildstats.info/nuget/Objectivity.Test.Automation.Common.NUnit)](https://www.nuget.org/packages/Objectivity.Test.Automation.Common.NUnit/)**
* **Objectivity.Test.Automation.Common.Features [![NuGet Badge](https://buildstats.info/nuget/Objectivity.Test.Automation.Common.Features)](https://www.nuget.org/packages/Objectivity.Test.Automation.Common.Features/)**
* **Objectivity.Test.Automation.Common.MsTest [![NuGet Badge](https://buildstats.info/nuget/Objectivity.Test.Automation.Common.MsTest)](https://www.nuget.org/packages/Objectivity.Test.Automation.Common.MsTest/)**
* **Objectivity.Test.Automation.Common.xUnit [![NuGet Badge](https://buildstats.info/nuget/Objectivity.Test.Automation.Common.xUnit)](https://www.nuget.org/packages/Objectivity.Test.Automation.Common.xUnit/)**

Checkout the code to see the implementation of framework and examples how to use it.

*    Firefox Driver

We installed 32 bit version of geckodriver for Firefox, if you are using Firefox 64 bit you have to uninstall current version and install https://www.nuget.org/packages/Selenium.WebDriver.GeckoDriver.Win64/ in your solution.

Option FirefoxUseLegacyImplementation is set as false in all App.config files, for Firefox 47 and below set it to true, more details [here](https://stackoverflow.com/questions/38916650/what-are-the-benefits-of-using-marionette-firefoxdriver-instead-of-the-old-selen/)
```
<add key="FirefoxUseLegacyImplementation" value="true" />
```

If you have problem with opening any of sub projects in Microsoft Visual Studio:
*    -run "_.nuget\NuGet.exe restore_" command in command line in folder with solution file TestFramework.sln

*  Install “SpecFlow” plugin. Select  Tools | Extensions and Updates from the menu in Visual Studio, switch to the Online search on the left and enter “SpecFlow” in the search field at the top right.

* Install nuget package [NUnit3TestAdapter](https://www.nuget.org/packages/NUnit3TestAdapter/) or Visual Studio Extension [NUnit 3 Test Adapter](https://visualstudiogallery.msdn.microsoft.com/0da0f6bd-9bb6-4ae3-87a8-537788622f2d) to run NUnit tests from Visual Studio. Select Tools | Extensions and Updates from the menu in Visual Studio, switch to the Online search on the left and enter “NUnit 3 Test Adapter” in the search field at the top right.

*    Install Sandcastle Help File Builder (all features) from [link](https://github.com/EWSoftware/SHFB/releases)

Projects examples of using Test Framework:

* Objectivity.Test.Automation.Tests.Angular for AngularJS
* Objectivity.Test.Automation.Tests.Features for Specflow
* Objectivity.Test.Automation.Tests.MsTests for MSTest
* Objectivity.Test.Automation.Tests.NUnit for NUnit
* Objectivity.Test.Automation.Tests.xUNIT for xUNIT
* Objectivity.Test.Automation.Tests.PageObjects for Page Object Pattern
* Objectivity.Test.Automation.Common.Documentation.shfbproj for building API documentation 
* Objectivity.Test.Automation.Tests.CloudProviderCrossBrowser for cross browser parallel test execution with BrowserStack\SauceLabs\TestingBot\SeleniumGrid
* Objectivity.Test.Automation.UnitTests for unit test of framework

### Provided features are listed in [README file.](https://github.com/ObjectivityLtd/Test.Automation/blob/master/README.md)

#### Where to start?
-------------
- See [Getting started](https://github.com/ObjectivityLtd/Test.Automation/wiki/Getting%20started).