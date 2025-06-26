<img align="left" src="https://github.com/ObjectivityLtd/Ocaramba/wiki/images/Ocaramba-logo-64x64.png">
Ocaramba framework to automate tests using Selenium WebDriver in C#

![Build status](https://github.com/Accenture/Ocaramba/actions/workflows/github-actions.yml/badge.svg)
[![BrowserStack Status](https://automate.browserstack.com/badge.svg?badge_key=VS9mU0F0ZTZnKzBtbE0yb3pRU0ttVXlKaENnWEJMaDFCTlg2Q1UwcTR3az0tLTZqYjdxb3ZTNzEyN251MzN6ZXFHOHc9PQ==--31d75cad9077a32207ec613dd10072305b5323e9)](https://automate.browserstack.com/public-build/VS9mU0F0ZTZnKzBtbE0yb3pRU0ttVXlKaENnWEJMaDFCTlg2Q1UwcTR3az0tLTZqYjdxb3ZTNzEyN251MzN6ZXFHOHc9PQ==--31d75cad9077a32207ec613dd10072305b5323e9)


Test Framework was designed in Objectivity to propose common way how people should create **Selenium WebDriver** tests:

Project API documentation can be found here: http://ObjectivityLtd.github.io/Ocaramba

[[images/ocarambadiagram.png]]


### Download Ocaramba Visual Studio templates [from marketplace](https://marketplace.visualstudio.com/items?itemName=Ocaramba.Ocaramba1)
[![Ocaramba Templates](https://img.shields.io/badge/get-Ocaramba_Templates-green.svg?color=4BC21F)](https://marketplace.visualstudio.com/items?itemName=Ocaramba.Ocaramba1)

### or install nuget package from nuget.org to use framework **in your test automation project**:

- Ocaramba ![NuGet Downloads](https://img.shields.io/nuget/dt/Ocaramba) ![NuGet Version](https://img.shields.io/nuget/v/Ocaramba)
- OcarambaLite ![NuGet Downloads](https://img.shields.io/nuget/dt/OcarambaLite) ![NuGet Version](https://img.shields.io/nuget/v/OcarambaLite) - lighten version without selenium drivers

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
* Ocaramba.Tests.NUnitExtentReports for NUnit featuring test execution HTML report based on ExtentReports framework
* Ocaramba.Tests.xUNIT for xUNIT
* Ocaramba.Tests.PageObjects for Page Object Pattern
* Ocaramba.Documentation.shfbproj for building API documentation 
* Ocaramba.Tests.CloudProviderCrossBrowser for cross browser parallel test execution with SauceLabs\TestingBot\SeleniumGrid
* Ocaramba.Tests.BrowserStack for cross browser parallel test execution with BrowserStack
* Ocaramba.UnitTests for unit test of framework

### Provided features are listed in [README file.](https://github.com/ObjectivityLtd/Ocaramba/blob/master/README.md)

#### Where to start?
-------------
- See [Getting started](https://github.com/ObjectivityLtd/Ocaramba/wiki/Getting%20started).