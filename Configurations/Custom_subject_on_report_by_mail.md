# Custom subject on report by mail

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

***Note: If the custom variable does not exist, it is null, or "", the default subject will be***
```text
${emojiUnicode} Selenium Reporter: #${virtualUserSuiteIdentifier} - ${testExecutionIdentifier} - status: ${status}`

``` 
