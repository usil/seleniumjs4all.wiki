# MODIFY SCREEN SIZE

If you want to modify the screen size of your tests, you must add in your ``` browserOptions.json ``` 
the parameter ```--window-size=width,heigth```

### Example
```json
{
  "options": {
    "addArguments": [
      "--log-level=1",
      "--no-sandbox",
      "--disable-gpu",
      "--disable-dev-shm-usage",
      "--headless",
      "--window-size=2200,1600"
    ],
    "setChromeBinaryPath": "C:\\Users\\Usuario\\AppData\\Local\\Chromium\\Application\\chrome.exe"
  }
}
```

***Note: This parameter is not mandatory, if you do not use it your screen will take a standard size***

# MODIFY CHROME BINARY PATH

If you want to modify the chrome binary path, you must add in your ``` browserOptions.json ``` 
the parameter ```setChromeBinaryPath```

### Example
```json
{
  "options": {
    "setChromeBinaryPath": "C:\\Users\\Usuario\\AppData\\Local\\Chromium\\Application\\chrome.exe"
  }
}
```

***Note: This parameter is not mandatory***