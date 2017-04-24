Web element locators in our framework can be parameterized `"//*[@title='{0}' and @ms.title='{1}']"`  by using Format method.

Example how to use it:
```csharp
private readonly ElementLocator fileLink = new ElementLocator(Locator.CssSelector, "a[href='download/{0}']");
...
this.Driver.GetElement(this.fileLink.Format("first_file.txt")).Click();
this.Driver.GetElement(this.fileLink.Format("second_file.txt")).Click();
```