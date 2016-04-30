Our test framework supports downloading files, in Firefox and Chrome browsers is perform by instructing the browser to download files to a specific location without being prompted. 

We implemented several methods in class [FileHelper](http://objectivitybss.github.io/Test.Automation/html/13e952e9-67f2-1de9-9196-7fb2abb9813d.htm) allow you to wait in your test until file will be downloaded.

### The location for downloading files can be set in _app.config_ file:

* by setting flag UseCurrentDirectory to true, the location will be the subfolder of the folder with you test project library (relative path).

```xml
<?xml version="1.0" encoding="utf-8"?>
...
    <!--Downloaded files, screenshots and page source location-->
    <add key="UseCurrentDirectory" value="true"/>
    <add key="DownloadFolder" value="\TestOutput"/>
...
</configuration>
```

* you can set flag UseCurrentDirectory to false and set DownloadFolder folder to absolute path
```xml
<?xml version="1.0" encoding="utf-8"?>
...
    <!--Downloaded files, screenshots and page source location-->
    <add key="UseCurrentDirectory" value="true"/>
    <add key="DownloadFolder" value="c:\Tests\TestOutput"/>
...
```

### You can wait for file on three ways:
* when you know the name of downloaded file, use:
```csharp
this.Driver.GetElement(this.fileLink.Format(fileName), "Click on file").Click();
FilesHelper.WaitForFileOfGivenName(fileName, this.DriverContext.DownloadFolder);
```

* when you know the type of downloaded file (extension), use:
```csharp
var filesNumber = FilesHelper.CountFiles(this.DriverContext.DownloadFolder, FileType.Txt);
this.Driver.GetElement(this.fileLink.Format("some-file.txt")).Click();
FilesHelper.WaitForFileOfGivenType(FileType.Txt, filesNumber, this.DriverContext.DownloadFolder);
FileInfo file = FilesHelper.GetLastFile(this.DriverContext.DownloadFolder, FileType.Txt);
```

* when you don't know the name and type of downloaded file (extension), use:
```csharp
var filesNumber = FilesHelper.CountFiles(this.DriverContext.DownloadFolder);
this.Driver.GetElement(this.fileLink.Format("some-file.txt")).Click();
FilesHelper.WaitForFile(filesNumber, this.DriverContext.DownloadFolder);
FileInfo file = FilesHelper.GetLastFile(this.DriverContext.DownloadFolder)
```

Here you can find examples of downloading files from [http://the-internet.herokuapp.com/download](https://github.com/ObjectivityBSS/Test.Automation/blob/master/Objectivity.Test.Automation.Tests.PageObjects/PageObjects/TheInternet/DownloadPage.cs)


