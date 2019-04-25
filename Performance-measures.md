Our framework allows you to measure time any of test step and displays average and 90 Percentile action time. These action time can be displayed as additional tests.  That functionality together with JMeter and Teamcity can be used for measuring performance of a web application on the client and server side. More details can be found [here](http://blog.objectivity.co.uk/measuring-performance-of-a-web-application-on-the-client-and-server-side/).

Example of performance test:
```csharp
namespace Ocaramba.Tests.NUnit.Tests
{
    using Automation.Tests.PageObjects.PageObjects.TheInternet;
    using global::NUnit.Framework;

    /// <summary>
    /// Tests to test framework
    /// </summary>
    [TestFixture]
    [Parallelizable(ParallelScope.Fixtures)]
    public class PerformanceTestsNUnit : ProjectTestBase
    {
        [Test]
        [Repeat(3)]
        public void HerokuappPerfTests()
        {
            this.DriverContext.PerformanceMeasures.StartMeasure();
            InternetPage internet = new InternetPage(this.DriverContext);
            internet.OpenHomePage();
            this.DriverContext.PerformanceMeasures.StopMeasure(TestContext.CurrentContext.Test.Name + "LoadingMainPage");
            this.DriverContext.PerformanceMeasures.StartMeasure();
            internet.GoToCheckboxesPage();
            this.DriverContext.PerformanceMeasures.StopMeasure(TestContext.CurrentContext.Test.Name + "LoadingCheckboxesPage");
        }
    }
}
```
Results of performance measures must be printed in [ProjectTestBase](https://github.com/ObjectivityLtd/Ocaramba/blob/master/Ocaramba.Tests.NUnit/ProjectTestBase.cs) class, more details [here](http://objectivityltd.github.io/Ocaramba/html/fff1cf94-c8b6-7708-0f94-7abd9f7bac65.htm). Our framework supports only displaying performance results in TeamCity and AppVeyor.
Below example of how use it for NUnit. 
```csharp
        /// <summary>
        /// After the class.
        /// </summary>
        [OneTimeTearDown]
        public void AfterClass()
        {
            PrintPerformanceResultsHelper.PrintAverageDurationMillisecondsInAppVeyor(this.DriverContext.PerformanceMeasures);
            PrintPerformanceResultsHelper.PrintPercentiles90DurationMillisecondsInAppVeyor(this.DriverContext.PerformanceMeasures);
            PrintPerformanceResultsHelper.PrintAverageDurationMillisecondsInTeamcity(this.DriverContext.PerformanceMeasures);
            PrintPerformanceResultsHelper.PrintPercentiles90DurationMillisecondsinTeamcity(this.DriverContext.PerformanceMeasures);
            this.DriverContext.Stop();
        }
```
Performance printing class API can be found [here](http://objectivityltd.github.io/Ocaramba/html/e0b238e7-5549-fcc4-3ed2-81652c3ca50f.htm).