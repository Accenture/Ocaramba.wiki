<img align="left" src="https://github.com/ObjectivityLtd/Ocaramba/wiki/images/Ocaramba-logo-64x64.png">
Ocaramba framework to automate tests using Selenium WebDriver in C#

[![Build status](https://ci.appveyor.com/api/projects/status/p8p3bndotyknv7rk/branch/master?svg=true)](https://ci.appveyor.com/project/ObjectivityAdminsTeam/ocaramba/branch/master)
[![Build status](https://ci.appveyor.com/api/projects/status/p8p3bndotyknv7rk?svg=true)](https://ci.appveyor.com/project/ObjectivityAdminsTeam/ocaramba)
[![AppVeyor tests](https://img.shields.io/appveyor/tests/ObjectivityAdminsTeam/ocaramba.svg)](https://ci.appveyor.com/project/ObjectivityAdminsTeam/ocaramba/build/tests)
[![Build Status](https://dev.azure.com/ocaramba/Ocaramba/_apis/build/status/ObjectivityLtd.Ocaramba?branchName=master)](https://dev.azure.com/ocaramba/Ocaramba/_build/latest?definitionId=2&branchName=master)
[![Azure DevOps tests](https://img.shields.io/azure-devops/tests/ocaramba/Ocaramba/Build/1?compact_message)](https://dev.azure.com/ocaramba/Ocaramba/Build/_build?definitionId=1&_a=summary)
[![BrowserStack Status](https://www.browserstack.com/automate/badge.svg?badge_key=TmV0eWg4WElNTVBER2M2YWZSYVc2UjFCS2tJWjV4TUEwOFFpb0FXdGZVND0tLTJqRkVubVhnQWd2NHlISkFnMlBsM0E9PQ==--f3a8ace2e27c1ddf49487dd172e969dcacef037d)](https://www.browserstack.com/automate/public-build/TmV0eWg4WElNTVBER2M2YWZSYVc2UjFCS2tJWjV4TUEwOFFpb0FXdGZVND0tLTJqRkVubVhnQWd2NHlISkFnMlBsM0E9PQ==--f3a8ace2e27c1ddf49487dd172e969dcacef037d)
[![Build Status](https://saucelabs.com/buildstatus/jraczek)](https://saucelabs.com/beta/builds/8de234710c7c46f1b5d0e9c9438e5d06)


Test Framework was designed in Objectivity to propose common way how people should create **Selenium WebDriver** tests:

Project API documentation can be found here: http://ObjectivityLtd.github.io/Ocaramba

### Download Ocaramba Visual Studio templates [from marketplace](https://marketplace.visualstudio.com/items?itemName=Ocaramba.Ocaramba1)
[![Ocaramba Templates](https://img.shields.io/badge/get-Ocaramba_Templates-green.svg?color=4BC21F)](https://marketplace.visualstudio.com/items?itemName=Ocaramba.Ocaramba1)

### or install nuget package from nuget.org to use framework **in your test automation project**:

* **Ocaramba [![NuGet Badge](https://buildstats.info/nuget/Ocaramba)](https://www.nuget.org/packages/Ocaramba/)**
* **OcarambaLite [![NuGet Badge](https://buildstats.info/nuget/OcarambaLite)](https://www.nuget.org/packages/OcarambaLite/)** - lighten version without selenium drivers

Checkout the code to see the implementation of framework and examples how to use it.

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

* Ocaramba.Tests.Angular for AngularJS
* Ocaramba.Tests.Features for Specflow
* Ocaramba.Tests.MsTests for MSTest
* Ocaramba.Tests.NUnit for NUnit
* Ocaramba.Tests.xUNIT for xUNIT
* Ocaramba.Tests.PageObjects for Page Object Pattern
* Ocaramba.Documentation.shfbproj for building API documentation 
* Ocaramba.Tests.CloudProviderCrossBrowser for cross browser parallel test execution with BrowserStack\SauceLabs\TestingBot\SeleniumGrid
* Ocaramba.UnitTests for unit test of framework

### Provided features are listed in [README file.](https://github.com/ObjectivityLtd/Ocaramba/blob/master/README.md)

#### Where to start?
-------------
- See [Getting started](https://github.com/ObjectivityLtd/Ocaramba/wiki/Getting%20started).