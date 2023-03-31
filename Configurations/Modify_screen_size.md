# Modify screen size

If you want to modify the screen size of your tests, you must add in your ``` browserOptions.json ``` 
the parameter ```--window-size=width,heigth```

## Example
```json
{
  "options": {
    "addArguments": [
      "--window-size=2200,1600"
    ]
  }
}
```

***Note: This parameter is not mandatory, if you do not use it your screen will take a standard size***