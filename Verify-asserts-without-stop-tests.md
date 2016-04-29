Our test framework supports Verify asserts methods, in case of failure by delegating asserts to Verify test will not be stop. Thanks to this all asserts from test can be verify and the result will be presented at the test end.

```csharp
Verify.That(
       this.DriverContext,
       () => Assert.AreEqual(5 + 7 + 2, forgotPassword.EnterEmail(5, 7, 2)),
       () => Assert.AreEqual("Your e-mail's been sent!", forgotPassword.ClickRetrievePassword));
```

[Verify API](http://objectivitybss.github.io/Test.Automation/html/047d2eaa-104e-3811-42cc-db44ae801c4b.htm)