Our framework allows you to measure average and 90 Percentile action time. That functionality together with JMeter and Teamcity can be used for measuring performance of a web application on the client and server side. More details can be found [here](http://blog.objectivity.co.uk/measuring-performance-of-a-web-application-on-the-client-and-server-side/).

Example of performance test:
```csharp
namespace Objectivity.Test.Automation.Tests.NUnit.Tests
{
    using Automation.Tests.PageObjects.PageObjects.TheInternet;
    using global::NUnit.Framework;

    /// <summary>
    /// Tests to test framework
    /// </summary>
    [TestFixture]
    public class PerformanceTestsNUnit : ProjectTestBase
    {
        [Test]
        [Repeat(3)]
        public void HerokuappTests()
        {
            new InternetPage(this.DriverContext).OpenHomePageAndMeasureTime();
        }
    }
}
```
Example of Page Object to use Performance measure functionality from our framework, more details [here](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.PageObjects/PageObjects/TheInternet/InternetPage.cs):
```csharp
        /// <summary>
        /// Methods for this HomePage
        /// </summary>
        /// <returns>Returns Homepage</returns>
        public InternetPage OpenHomePageAndMeasureTime()
        {
            var url = BaseConfiguration.GetUrlValue;
            this.Driver.NavigateToAndMeasureTime(new Uri(url), waitForAjax: true);
            Logger.Info(CultureInfo.CurrentCulture, "Opening page {0}", url);
            return this;
}
```

Performance class API can be found [here](http://ObjectivityLtd.github.io/Test.Automation/html/611a4090-f274-1c21-b671-93b6053744c6.htm).