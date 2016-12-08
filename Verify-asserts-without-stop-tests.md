Our test framework supports Verify asserts methods, in case of failure by delegating asserts to Verify test will not be stop. Thanks to this all asserts from test can be verify and the result are presented at the test end.

```csharp
Verify.That(
       this.DriverContext,
       () => Assert.AreEqual(5 + 7 + 2, forgotPassword.EnterEmail(5, 7, 2)),
       () => Assert.AreEqual("Your e-mail's been sent!", forgotPassword.ClickRetrievePassword));
```
You can set if screenshot will be taken or page source will be saved in case of failure of delegated assert (by default both are disabled).

```csharp
Verify.That(this.DriverContext, () => Assert.IsFalse(flag), true, true);
Verify.That(
    this.DriverContext,
    true,
    false,
    () => Assert.AreEqual(5 + 7 + 2, forgotPassword.EnterEmail(5, 7, 2)),
    () => Assert.AreEqual("Your e-mail's been sent!", forgotPassword.ClickRetrievePassword));
```

[Verify API](http://ObjectivityLtd.github.io/Test.Automation/html/047d2eaa-104e-3811-42cc-db44ae801c4b.htm)