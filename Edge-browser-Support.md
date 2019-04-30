Go to [microsoft webdriver](https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/#downloads) and follow the instruction 
> Pre-Installed Microsoft Edge
>Microsoft WebDriver for Microsoft Edge version 18 is a Windows Feature on Demand.
>To install run the following in an elevated command prompt:

`DISM.exe /Online /Add-Capability /CapabilityName:Microsoft.WebDriver~~~~0.0.1.0`

>For builds prior to 18, download the approriate driver for your installed version of Microsoft Edge

In app.config set  `<add key="PathToEdgeDriverDirectory" value="C:\Windows\SysWOW64\"/>`
Implementation in [framework](https://github.com/ObjectivityLtd/Ocaramba/blob/master/Ocaramba/DriverContext.cs#L529) according to [issue](https://developer.microsoft.com/en-us/microsoft-edge/platform/issues/19201233/)