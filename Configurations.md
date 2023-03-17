# MODIFY SCREEN SIZE

If you want to modify the screen size of your tests, you must add in your ``` browserOptions.json ``` 
the parameter ```--window-size=width,heigth```

### Example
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

# CUSTOM SUBJECT ON REPORT BY MAIL

If you want to customize its subject, you need to add in your ```testOptions.json``` in the **smt** object the variable ```customEmailSubjectPattern```

## Variables

<table>
    <tr> 
        <th>Variable</th>
        <th>Description</th>
    </tr>
    <tr> 
        <td>emojiUnicode</td>
        <td>Emoji in Unicode format</td>
    </tr>
    <tr> 
        <td>status</td>
        <td>result status of the entire test</td>
     </tr>
     <tr> 
        <td>virtualUserSuiteIdentifier</td>
        <td>name by which the entire test is identified</td>
     </tr>
     <tr> 
        <td>testExecutionIdentifier</td>
        <td>randomly generated identifier</td>
     </tr>
</table>

### Examples

- Text only 
```json
{
  ...,
  "smtp": {
    ...,
    "customEmailSubjectPattern": "Subject report test only"
  },
}
```
- Text and variables 
```json
{
  ...,
  "smtp": {
    ...,
    "customEmailSubjectPattern": "Subject report ${emojiUnicode} - ${virtualUserSuiteIdentifier} By User"
  },
}
```
- Text, variables and eviroments variables.
```json
{
  ...,
  "smtp": {
    ...,
    "customEmailSubjectPattern": "Subject report ${emojiUnicode} - ${virtualUserSuiteIdentifier} By ${env:USER_DEFAULT} with id ${env:userId}"
  },
}
```

***Note: If the custom variable does not exist, it is null, or "", the default subject will be ```${emojiUnicode} Selenium Reporter: #${virtualUserSuiteIdentifier} - ${testExecutionIdentifier} - status: ${status}`***
