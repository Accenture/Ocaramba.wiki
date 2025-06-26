Our framework allows you to take screenshots: selenium browser, screenshots of elements. It also allows you to save page source.

# Screenshots can be taken automatically in case of test failure by setting it in _app.config_ file:

```json
...
    "SeleniumScreenShotEnabled" :true,
    "GetPageSourceEnabled" :true
...
</configuration>
```

Folder where screenshots will be saved is also set in in _app.config_ file:

```json
...
    "UseCurrentDirectory" :true,
    "ScreenShotFolder" :"TestOutput",
    "PageSourceFolder" :"TestOutput"
...
```
