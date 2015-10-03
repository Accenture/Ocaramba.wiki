To get started using **Objectivity Test Framework** simply copy and change one of example project:

*     Objectivity.Test.Automation.Features for Specflow
*     Objectivity.Test.Automation.MsTests for MSTest
*     Objectivity.Test.Automation.NunitTests for NUnit

or create a class library project in Visual Studio and install all necessary libraries including unit tests, Objectivity.Test.Automation.Common and any **Selenium WebDriver**. In this tutorial we will install [NUnit](https://www.nuget.org/packages/NUnit/2.6.4), [NUnitTestAdapter](https://www.nuget.org/packages/NUnitTestAdapter/), [Selenium WebDriver](https://www.nuget.org/packages/Selenium.WebDriver/) and [Objectivity.Test.Automation.Common](https://www.nuget.org/packages/Objectivity.Test.Automation.Common/).
You can do this by selecting the packages via the Tools>NuGet Package Manager>Manage NuGet Packages for Solution dialog or run the following commands in the Package Manager Console:

```
PM> Install-Package NUnit -Version 2.6.4
PM> Install-Package NUnitTestAdapter
PM> Install-Package Selenium.WebDriver
PM> Install-Package Objectivity.Test.Automation.Common
```
