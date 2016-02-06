Framework to automate tests using **Selenium WebDriver**

Test Framework was designed in Objectivity to propose common way how people should create **Selenium WebDriver** tests:

Project API documentation can be found here: http://objectivitybss.github.io/Test.Automation

### Following nuget packages are available for installing

* **Objectivity.Test.Automation.Common.NUnit**
* **Objectivity.Test.Automation.Common.Features**
* **Objectivity.Test.Automation.Common.MsTest**
* **Objectivity.Test.Automation.Common.xUNIT**

### It provides following features:

*     Possibility to Use MSTest or NUnit framework
*     Specflow ready
*     Written entirely in C#
*     Contains example projects how to use it
*     Allows to use Chrome, Firefox or Internet Explorer
*     Extends Webdriver by additional methods like JavaScriptClick, WaitForAjax, etc.
*     Automatically waits when locating element for specified time and conditions
*     Page Object Pattern
*     More common locators, e.g: "//*[@title='{0}' and @ms.title='{1}']"
*     Several methods to interact with kendo controls
*     Verify along with Assert
*     Measures average and 90 Percentile action times
*     DataDriven for NUnit and MSTest with examples
*     Possibility to take full desktop screen shot
*     Logging (including selenium events)
*     Files downloading (Firefox, Chrome)
*     Ready for parallel tests execution

Projects examples of using Test Framework:

*     Objectivity.Test.Automation.Tests.Features for Specflow
*     Objectivity.Test.Automation.Tests.MsTests for MSTest
*     Objectivity.Test.Automation.Tests.NUnit for NUnit
*     Objectivity.Test.Automation.Tests.PageObjects for Page Object Pattern

#### Where to start?
-------------
- See [Getting started](https://github.com/ObjectivityBSS/Test.Automation/wiki/Getting%20started).