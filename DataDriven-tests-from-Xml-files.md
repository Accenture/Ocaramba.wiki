# 1. NUnit test framework
## 1.1 Data driven tests from Xml files
Data driven tests from Xml files are not supported with NUnit by default, but you can use [DataDrivenHelper](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.NUnit/DataDriven/DataDrivenHelper.cs) class methods from our Test.Automation framework to read
xml files and pass test data to your tests.

### 1.1.1 Just add xml file with test data to your NUnit project e.g:
```xml
<?xml version="1.0" encoding="utf-8"?>
<tests>
  <credential user="tomsmith" password="SuperSecretPassword!" message="You logged into a secure area!"/>
  <credential user="wronguser" password="wrongpassword" message="Your username is invalid!"/>
  <links number="3"/>
</tests>
```
Make sure that file properties "Copy to Output Directory" is set to "Copy always" and proper path (relative) is set to that file in _[App.config](https://github.com/ObjectivityLtd/Test.Automation/wiki/Description%20of%20App.config%20file)_ file.
```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
 <appSettings>
...
 <add key="DataDrivenFile" value="\DataDriven\DataDriven.xml" />
...
 </appSettings>
</configuration>
```

### 1.1.2 Create a class for relation between data driven tests and xml file with test data e.g:
```csharp
namespace Objectivity.Test.Automation.Tests.NUnit.DataDriven
{
    using System.Collections;

    /// <summary>
    /// DataDriven methods for NUnit test framework
    /// </summary>
    public static class TestData 
    {

        public static IEnumerable Credentials
        {
            get { return DataDrivenHelper.ReadDataDriveFile(ProjectBaseConfiguration.DataDrivenFile, "credential", new[] { "user", "password" }, "credential"); }
        }

        public static IEnumerable LinksSetTestName
        {
            get { return DataDrivenHelper.ReadDataDriveFile(ProjectBaseConfiguration.DataDrivenFile, "links", new[] { "number" }, "Count_links"); }
        }
    }
}
```
Where calling the method ReadDataDriveFile()
```csharp
DataDrivenHelper.ReadDataDriveFile(ProjectBaseConfiguration.DataDrivenFile, "links", new[] { "number" }, "Count_links");
```
from its definitions:
```csharp
public static IEnumerable<TestCaseData> DataDrivenHelper.ReadDataDriveFile(string folder, string testData, string[] diffParam, [Optional] string testName);
```
*folder* - Full path to XML DataDriveFile file

*testData* - Name of the child element in xml file

*diffParam* - Values of listed parameters will be used in test case name

*testName* - Name of the test, use as prefix for test case name

Definition of class DataDrivenHelper can be found [here](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.NUnit/DataDriven/DataDrivenHelper.cs)

### 1.1.3 Set tests to use test data from xml file e.g:
```csharp
namespace Objectivity.Test.Automation.Tests.NUnit.Tests
{
    using System.Collections.Generic;

    using global::NUnit.Framework;

    using Objectivity.Test.Automation.Common;
    using Objectivity.Test.Automation.Tests.NUnit.DataDriven;
    using Objectivity.Test.Automation.Tests.PageObjects.PageObjects.TheInternet;

    [TestFixture]
    [Parallelizable(ParallelScope.Fixtures)]
    public class HerokuappTestsNUnit : ProjectTestBase
    {
        [Test]
        [TestCaseSource(typeof(TestData), "Credentials")]
        public void FormAuthenticationPageTest(IDictionary<string, string> parameters)
        {
            new InternetPage(this.DriverContext).OpenHomePage().GoToFormAuthenticationPage();

            var formFormAuthentication = new FormAuthenticationPage(this.DriverContext);
            formFormAuthentication.EnterUserName(parameters["user"]);
            formFormAuthentication.EnterPassword(parameters["password"]);
            formFormAuthentication.LogOn();
            Verify.That(
                this.DriverContext,
                () => Assert.AreEqual(parameters["message"], formFormAuthentication.GetMessage));

        }

        [Test]
        [TestCaseSource(typeof(TestData), "LinksSetTestName")]
        public void CountLinksAtShiftingContentTest(IDictionary<string, string> parameters)
        {
            new InternetPage(this.DriverContext).OpenHomePage().GoToShiftingContentPage();

            var links = new ShiftingContentPage(this.DriverContext);
            Verify.That(this.DriverContext, () => Assert.AreEqual(parameters["number"], links.CountLinks()));
        }
    }
}
```

Where 
```csharp
[TestCaseSource(typeof(TestData), "Credentials")]
```
*TestData* is a a class for relation between data driven tests and xml file from 1.1.2

*"Credentials"* is a method from *TestData* class.

Names of test are set dynamically by the values of test data read from xml file e.g:

[[images/NUnitDataDrivenTestNames.png]]

### 1.1.4 If you want to execute any of your test repeatedly with different test data, just repeat 
as many time as you need corresponding child element in xml file 

```xml
<credential user="tomsmith" password="SuperSecretPassword!" message="You logged into a secure area!"/>
<credential user="wronguser" password="wrongpassword" message="Your username is invalid!"/>
```

### 1.1.5 If you don't need to set test case name use overridden method
```csharp
 public static IEnumerable Links
        {
            get { return DataDrivenHelper.ReadDataDriveFile(ProjectBaseConfiguration.DataDrivenFile, "links"); }
        }
```

from its definitions:
```csharp
public static IEnumerable<TestCaseData> DataDrivenHelper.ReadDataDriveFile(string folder, string testData);
```
*folder* - Full path to XML DataDriveFile file

*testData* - Name of the child element in xml file

and set test use that method *"Links"*
```csharp
[Test]
[TestCaseSource(typeof(TestData), "Links")]
public void CountLinksAtShiftingContentTest(IDictionary<string, string> parameters)
 {
      new InternetPage(this.DriverContext).OpenHomePage().GoToShiftingContentPage();

      var links = new ShiftingContentPage(this.DriverContext);
      Verify.That(this.DriverContext, () => Assert.AreEqual(parameters["number"], links.CountLinks()));
 }
```
Names of test remain unchanged e.g:

[[images/NUnitDataDrivenDoNotSetTestName.png]]
 
### 1.1.6 Examples of implementation can be found here: 
- [Tests class](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.NUnit/Tests/HerokuappTestsNUnit.cs)
- [TestData class](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.NUnit/DataDriven/TestData.cs)
- [DataDrivenHelper class](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.NUnit/DataDriven/DataDrivenHelper.cs)
- [XML file with test data](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.NUnit/DataDriven/DataDriven.xml)

## 1.2 Data driven tests from Excel files 
Data driven tests from Excel files are not supported with NUnit by default, but you can use [DataDrivenHelper](https://github.com/ObjectivityLtd/Test.Automation/blob/3.1.1/Objectivity.Test.Automation.Tests.NUnit/DataDriven/DataDrivenHelper.cs) class methods from our Test.Automation framework to read
Excel xlsx files and pass test data to your tests. You need to install first [NPOI](https://www.nuget.org/packages/NPOI/).

### 1.2.1 Just add [Excel xlsx](https://github.com/ObjectivityLtd/Test.Automation/blob/3.1.1/Objectivity.Test.Automation.Tests.NUnit/DataDriven/DataDriven.xlsx) file with test data to your NUnit project e.g

[[images/DataDrivenExcelFile.png]]

Make sure that file properties "Copy to Output Directory" is set to "Copy always" and proper path (relative) is set to that file in _[App.config](https://github.com/ObjectivityLtd/Test.Automation/wiki/Description%20of%20App.config%20file)_ file.
```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
 <appSettings>
...
   <add key="DataDrivenFileXlsx" value="\DataDriven\DataDriven.xlsx"/>
...
 </appSettings>
</configuration>
```

### 1.2.2 Create a class for relation between data driven tests and xlsx file with test data e.g:
```csharp
namespace Objectivity.Test.Automation.Tests.NUnit.DataDriven
{
    using System.Collections;

    /// <summary>
    /// DataDriven methods for NUnit test framework
    /// </summary>
    public static class TestData 
    {

        public static IEnumerable CredentialsExcel
        {
            get { return DataDrivenHelper.ReadXlsxDataDriveFile(ProjectBaseConfiguration.DataDrivenFileXlsx, "credential", new[] { "user", "password" }, "credentialExcel"); }
        }

        public static IEnumerable LinksExcel
        {
            get { return DataDrivenHelper.ReadXlsxDataDriveFile(ProjectBaseConfiguration.DataDrivenFileXlsx, "links"); }
        }
    }
}
```
Where calling the method ReadXlsxDataDriveFile()
```csharp
DataDrivenHelper.ReadXlsxDataDriveFile(ProjectBaseConfiguration.DataDrivenFileXlsx, "credential", new[] { "user", "password" }, "credentialExcel");
```
from its definitions:
```csharp
 public static IEnumerable<TestCaseData> ReadXlsxDataDriveFile(string path, string sheetName, [Optional] string[] diffParam, [Optional] string testName)
```
*path* - Full path to Excel DataDriveFile file

*sheetName* - Name of the sheet at xlsx file.

*diffParam* - Optional values of listed parameters will be used in test case name.

*testName* - Optional name of the test, use as prefix for test case name.

Definition of class DataDrivenHelper can be found [here](https://github.com/ObjectivityLtd/Test.Automation/blob/3.1.1/Objectivity.Test.Automation.Tests.NUnit/DataDriven/DataDrivenHelper.cs)

### 1.2.3 Set tests to use test data from xlsx file e.g:
```csharp
namespace Objectivity.Test.Automation.Tests.NUnit.Tests
{
    using System.Collections.Generic;

    using global::NUnit.Framework;

    using Objectivity.Test.Automation.Common;
    using Objectivity.Test.Automation.Tests.NUnit.DataDriven;
    using Objectivity.Test.Automation.Tests.PageObjects.PageObjects.TheInternet;

    [TestFixture]
    [Parallelizable(ParallelScope.Fixtures)]
    public class HerokuappTestsNUnit : ProjectTestBase
    {
        [Test]
        [TestCaseSource(typeof(TestData), "CredentialsExcel")]
        public void FormAuthenticationPageExcelTest(IDictionary<string, string> parameters)
        {
            new InternetPage(this.DriverContext).OpenHomePage().GoToFormAuthenticationPage();

            var formFormAuthentication = new FormAuthenticationPage(this.DriverContext);
            formFormAuthentication.EnterUserName(parameters["user"]);
            formFormAuthentication.EnterPassword(parameters["password"]);
            formFormAuthentication.LogOn();
            Verify.That(
                this.DriverContext,
                () => Assert.AreEqual(parameters["message"], formFormAuthentication.GetMessage));
        }
        
        [Test]
        [TestCaseSource(typeof(TestData), "LinksExcel")]
        public void CountLinksAndSetTestNameAtShiftingContentExcelTest(IDictionary<string, string> parameters)
        {
            new InternetPage(this.DriverContext).OpenHomePage().GoToShiftingContentPage();

            var links = new ShiftingContentPage(this.DriverContext);
            Verify.That(this.DriverContext, () => Assert.AreEqual(parameters["number"], links.CountLinks()));
        }

    }
}
```

Where 
```csharp
[TestCaseSource(typeof(TestData), "CredentialsExcel")]
```
*TestData* is a a class for relation between data driven tests and xlsx file from 1.2.2

*"CredentialsExcel"* is a method from *TestData* class.

Names of test are set dynamically by the values of test data read from xlsx file e.g:

[[images/DataDrivenExcelFileTestNames.png]]

### 1.2.4 If you want to execute any of your test repeatedly with different test data, just repeat 
as many time as you need corresponding row in xlsx file 


### 1.2.5 If you don't need to set test case name use overridden method
```csharp
        public static IEnumerable LinksExcel
        {
            get { return DataDrivenHelper.ReadXlsxDataDriveFile(ProjectBaseConfiguration.DataDrivenFileXlsx, "links"); }
        }
```

and set test use that method *"LinksExcel"*
```csharp
[Test]
[TestCaseSource(typeof(TestData), "LinksExcel")]
public void CountLinksAndSetTestNameAtShiftingContentExcelTest(IDictionary<string, string> parameters)
{
 new InternetPage(this.DriverContext).OpenHomePage().GoToShiftingContentPage();

 var links = new ShiftingContentPage(this.DriverContext);
  Verify.That(this.DriverContext, () => Assert.AreEqual(parameters["number"], links.CountLinks()));
}
```

Name of test will be set from name of Excel sheet plus row number.
 
### 1.2.6 Examples of implementation can be found here: 
- [Tests class](https://github.com/ObjectivityLtd/Test.Automation/blob/3.1.1/Objectivity.Test.Automation.Tests.NUnit/Tests/HerokuappTestsDataDrivenNUnit.cs)
- [TestData class](https://github.com/ObjectivityLtd/Test.Automation/blob/3.1.1/Objectivity.Test.Automation.Tests.NUnit/DataDriven/TestData.cs)
- [DataDrivenHelper class](https://github.com/ObjectivityLtd/Test.Automation/blob/3.1.1/Objectivity.Test.Automation.Tests.NUnit/DataDriven/DataDrivenHelper.cs)
- [Excel xlsx file with test data](https://github.com/ObjectivityLtd/Test.Automation/blob/3.1.1/Objectivity.Test.Automation.Tests.NUnit/DataDriven/DataDriven.xlsx)


# 2. MSTest test framework
Data driven tests from Xml or Csv files are supported with MSTest by default.

## 2.1 DataDrive from XML file

### 2.1.1 Just add xml file with test data to your MSTest project e.g:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Rows>
  <Links>
    <number>5</number>
  </Links>
  <credential>
    <user>tomsmith</user>
    <password>SuperSecretPassword!</password>
    <message>You logged into a secure area!</message>
  </credential>
  <credential>
    <user>wronguser</user>
    <password>wrongpassword</password>
    <message>Your username is invalid!</message>
  </credential>
</Rows>
```

### 2.1.2 Set tests to use that file e.g:
```csharp
namespace Objectivity.Test.Automation.Tests.MsTest.Tests
{
    using System;
    using System.Diagnostics.CodeAnalysis;

    using Microsoft.VisualStudio.TestTools.UnitTesting;

    using Objectivity.Test.Automation.Common;
    using Objectivity.Test.Automation.Common.Extensions;
    using Objectivity.Test.Automation.Tests.PageObjects.PageObjects.TheInternet;

    [TestClass]
    public class HerokuappTestsMsTest : ProjectTestBase
    {
       [DeploymentItem("Objectivity.Test.Automation.MsTests\\DDT.xml"),
        DataSource("Microsoft.VisualStudio.TestTools.DataSource.XML",
        "|DataDirectory|\\DDT.xml", "credential",
         DataAccessMethod.Sequential), TestMethod]
        public void FormAuthenticationPageTest()
        {
            new InternetPage(this.DriverContext).OpenHomePage().GoToFormAuthenticationPage();

            var formFormAuthentication = new FormAuthenticationPage(this.DriverContext);
            formFormAuthentication.EnterUserName((string)this.TestContext.DataRow["user"]);
            formFormAuthentication.EnterPassword((string)this.TestContext.DataRow["password"]);
            formFormAuthentication.LogOn();
            Assert.AreEqual((string)this.TestContext.DataRow["message"], formFormAuthentication.GetMessage);
        }
    }
}
```

## 2.2 DataDrive from Csv file

### 2.2.1 Just add csv file (ANSI coding) e.g. DDT.csv with test data to your MSTest project e.g:
```
user, password, message
tomsmith,SuperSecretPassword!,You logged into a secure area!
wronguser,wrongpassword,Your username is invalid!
```

### 2.2.2 Set tests to use that file e.g:
```csharp
        [DeploymentItem("Objectivity.Test.Automation.MsTests\\DDT.csv")]
        [DataSource("Microsoft.VisualStudio.TestTools.DataSource.CSV", "|DataDirectory|\\DDT.csv", "DDT#csv", DataAccessMethod.Sequential)]
        [TestMethod]
        public void FormAuthenticationPageCsvDataDrivenTest()
        {
            var formFormAuthentication = new InternetPage(this.DriverContext)
                .OpenHomePage()
                .GoToFormAuthenticationPage();

            formFormAuthentication.EnterUserName((string)this.TestContext.DataRow["user"]);
            formFormAuthentication.EnterPassword((string)this.TestContext.DataRow["password"]);
            formFormAuthentication.LogOn();
            Verify.That(
                this.DriverContext,
                () => Assert.AreEqual((string)this.TestContext.DataRow["message"], formFormAuthentication.GetMessage));
        }
```

## 2.3 Examples of implementation can be found here: 
- [Tests class](https://github.com/ObjectivityLtd/Test.Automation/blob/3.1.1/Objectivity.Test.Automation.Tests.MsTest/Tests/HerokuappTestsMsTest.cs)
- [XML file with test data](https://github.com/ObjectivityLtd/Test.Automation/blob/3.1.1/Objectivity.Test.Automation.Tests.MsTest/DDT.xml)
- [CSV file with test data](https://github.com/ObjectivityLtd/Test.Automation/blob/3.1.1/Objectivity.Test.Automation.Tests.MsTest/DDT.csv)