# This version of ChromeDriver only supports

Full error log is

```
Message: session not created: This version of ChromeDriver only supports Chrome version xyz
```

Usually for windows users. To fix it, [download the exact chrome driver](https://github.com/usil/seleniumjs4all/wiki/ChromeDriver) for your chrome version and add the **webDriverAbsoluteLocation** to the **browserOptions.json** 

```json
{
  "options": {
    "addArguments": [...]
  },
  "webDriverAbsoluteLocation" : "C:\\Users\\Jane\\Downloads\\chromedriver-win64\\chromedriver.exe"
}
```