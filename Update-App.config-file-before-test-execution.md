You can use PowerShell set_AppConfig_for_tests.ps1 script for updating App.config file before test execution. Script can be found in folder _"\scripts"_ [set_AppConfig_for_tests.ps1](https://github.com/ObjectivityLtd/Test.Automation/blob/master/scripts/set_AppConfig_for_tests.ps1)

Parameters:
- OutDir: Working directory.
- onfigName: Name of config file for update.
- section: Name of section in config file for update.
- keys: Names of keys for update separated by |.
- values:Values of keys for update separated by |, in same order as keys.
- logValues: By default displaying values of keys in logs is disabled. Set it to $true to display key values in logs.

```powershell
    .\scripts\set_AppConfig_for_tests ".\Objectivity.Test.Automation.Tests.BrowserStackCrossBrowser\bin\Debug" "Objectivity.Test.Automation.Tests.NUnit.dll.config" "//DriverCapabilities" "browserstack.user|browserstack.key" "key1value|key2value"
 ```
In order to display key values in logs, set logValues to $true  
 ```powershell
    .\scripts\set_AppConfig_for_tests.ps1 ".\Objectivity.Test.Automation.Tests.BrowserStackCrossBrowser\bin\Debug" "Objectivity.Test.Automation.Tests.NUnit.dll.config" "//DriverCapabilities" "browserstack.user|browserstack.key" "key1value|key2value" $true
 ```