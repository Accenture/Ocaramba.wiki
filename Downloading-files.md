Our test framework supports downloading files, in Firefox and Chrome browsers is perform by instructing the browser to download files to a specific location without being prompted. 

We implemented several methods in class [FileHelper](http://objectivitybss.github.io/Test.Automation/html/13e952e9-67f2-1de9-9196-7fb2abb9813d.htm) allow you to wait in your test until file will be downloaded.

You can wait for file on three ways:
* when you know the name of downloaded file, use:
```csharp
this.Driver.GetElement(this.fileLink.Format(fileName), "Click on file").Click();
FilesHelper.WaitForFileOfGivenName(fileName, this.DriverContext.DownloadFolder);
```

Here you can find examples of downloading files from [http://the-internet.herokuapp.com/download](https://github.com/ObjectivityBSS/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.PageObjects/PageObjects/TheInternet/DownloadPage.cs)


