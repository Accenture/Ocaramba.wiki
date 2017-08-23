MsTest unit tests in Visual Studio can be configured by using a *.runsettings file or *.testsettings. It depends on Visual Studio version you using or test runner version. 

Both files should be added as a content to your project during installation of each Objectivity.Test.Automation.Common.MsTest nuget package.

One of solution is to use:

* _[RunSettings.runsettings](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.MsTest/Runsettings.runsettings)_ file. More details can be found [here](https://msdn.microsoft.com/en-us/library/jj635153.aspx) or here [how to run unit tests mstest in parallel](http://stackoverflow.com/questions/3917060/how-to-run-unit-tests-mstest-in-parallel).

```xml
<?xml version="1.0" encoding="UTF-8"?>
<RunSettings>
	<RunConfiguration>
    <MaxCpuCount>4</MaxCpuCount>
		<ResultsDirectory>.\</ResultsDirectory>
	 </RunConfiguration>
<!-- MSTest adapter -->
  <MSTest>
    <CaptureTraceOutput>false</CaptureTraceOutput>
    <DeleteDeploymentDirectoryAfterTestRunIsComplete>False</DeleteDeploymentDirectoryAfterTestRunIsComplete>
    <DeploymentEnabled>False</DeploymentEnabled>
<!--<SettingsFile>.\Testsettings.testsettings</SettingsFile>
    <ForcedLegacyMode>true</ForcedLegacyMode>-->
  </MSTest>
</RunSettings>
```
* Or to use combination of _[RunSettings.runsettings](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.MsTest/Runsettings.runsettings)_ file and _[Testsettings.testsettings](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.MsTest/Testsettings.testsettings)_ file.

RunSettings.runsettings
```xml
<?xml version="1.0" encoding="UTF-8"?>
<RunSettings>
	<RunConfiguration>
    <!--<MaxCpuCount>4</MaxCpuCount>-->
		<ResultsDirectory>.\</ResultsDirectory>
	 </RunConfiguration>
<!-- MSTest adapter -->
  <MSTest>
    <CaptureTraceOutput>false</CaptureTraceOutput>
    <DeleteDeploymentDirectoryAfterTestRunIsComplete>False</DeleteDeploymentDirectoryAfterTestRunIsComplete>
    <DeploymentEnabled>False</DeploymentEnabled>
    <SettingsFile>.\Testsettings.testsettings</SettingsFile>
    <ForcedLegacyMode>true</ForcedLegacyMode>
  </MSTest>
</RunSettings>
```

Testsettings.testsettings
```xml
<?xml version="1.0" encoding="UTF-8"?>
<TestSettings name="Local" id="164f37f6-b408-4a43-9caa-97fe6ccd4dc4" xmlns="http://microsoft.com/schemas/VisualStudio/TeamTest/2010">
  <Description>These are default test settings for a local test run.</Description>
  <Deployment enabled="false"/>
  <Execution parallelTestCount = "2">
	<TestTypeSpecific />
    <AgentRule name="Execution Agents">
    </AgentRule>
  </Execution>
</TestSettings>
```

* Or use only _[Testsettings.testsettings](https://github.com/ObjectivityLtd/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.MsTest/Testsettings.testsettings)_ file.

* In Visual Studio remember to set proper configuration file in _Test_ menu
[[images/testsettings.png]]