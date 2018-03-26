In some scenarios, you may require more control over the browser capabilities you set.  You can achieve this by using the **CapabilitiesSet** event against the **DriverContext**.

This event fires after all the capabilities have bee read from the configuration file, but before the driver is created.  It can be useful for creating runtime dependent capabilities.

```csharp

// SpecFlow example

[Binding]
public class ProjectTestBase : TestBase
{
    private readonly ScenarioContext scenarioContext;
    private readonly DriverContext driverContext = new DriverContext();

    /// <summary>
    /// Initializes a new instance of the <see cref="ProjectTestBase"/> class.
    /// </summary>
    /// <param name="scenarioContext"> Scenario Context </param>
    public ProjectTestBase(ScenarioContext scenarioContext)
    {
        if (scenarioContext == null)
        {
            throw new ArgumentNullException("scenarioContext");
        }
        this.scenarioContext = scenarioContext;
        this.driverContext.CapabilitiesSet += DriverContext_CapabilitiesSet; ;
    }
    
    private void DriverContext_CapabilitiesSet(object sender, CapabilitiesSetEventArgs args)
    {
        if (args == null || args.Capabilities == null)
        {
            throw new ArgumentNullException();
        }

        // Check for an existing capability
        if (args.Capabilities.GetCapability("testcapability") != null)
        {
            // Capability Exists
            .... Do something ....
        }
        else
        {
            // Add the capability
            args.Capabilities.SetCapability("testcapability", ..some value..);
        }
    }
}
```

```csharp

// NUnit example
public class ProjectTestBase : TestBase
    {
        private static readonly Logger Logger = LogManager.GetCurrentClassLogger();

        private readonly DriverContext
            driverContext = new DriverContext();

        public ProjectTestBase()
        {
            this.driverContext.CapabilitiesSet += this.DriverContext_CapabilitiesSet;
        }

        private void DriverContext_CapabilitiesSet(object sender, CapabilitiesSetEventArgs args)
       {
        if (args == null || args.Capabilities == null)
        {
            throw new ArgumentNullException();
        }

        // Check for an existing capability
        if (args.Capabilities.GetCapability("testcapability") != null)
        {
            // Capability Exists
            .... Do something ....
        }
        else
        {
            // Add the capability
            args.Capabilities.SetCapability("testcapability", ..some value..);
        }
    }
}
```

Example can be found [here](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.BrowserStackCrossBrowser/ProjectTestBase.cs)