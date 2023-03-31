# Send report by mail

If you want to send mail with the generated report when you execute your tests, you need ...

## Steps
1. Create testOptions.json file.

Example in `testOptions.json` file

```json
{
  "filterByTestName": [],
  "virtualUserMultiplier": 1,
  "reportWeb":true,
  "reportMode": "staticDeep",
  "columnNames": ["enterprise", "feature", "scenario"],
  "smtp": {
    "enableSmtpNotification": "${ENABLE_SMTP_NOTIFICATION}",
    "disableMailNotificationOnSuccess": "${DISABLE_MAIL_NOTIFICATION_ON_SUCCESS}",
    "smtpHost": "${SMTP_HOST}",
    "smtpPort": "${SMTP_PORT}",
    "smtpUser": "${SMTP_USER}",
    "smtpPassword": "${SMTP_PASSWORD}",
    "smtpSecure": "${SMTP_SECURE}",
    "smtpTlsCiphers": "${SMTP_TLS_CIPHERS}",
    "smtpSenderDisplayname": "${SMTP_SENDER_DISPLAYNAME}",
    "smtpRecipients": "${SMTP_RECIPIENTS}"
  },
  "virtualUserSuites": [
    {
      "skip": false,
      "identifier": "first-test",
      "filterByTestName": [],
      "variables": {
        "acmeBaseUrl": "https://acme.com",
        "acmeApiKey": "${API_KEY}"
      }
    }
  ]
}

```
2. Export the next variables:

| Variable                             | Description                                    | Default Value |
| ------------------------------------ | ---------------------------------------------- | ------------- |
| ENABLE_SMTP_NOTIFICATION                  | If you want to send mail with report, this variable should be equals to <b>true</b>               |           |
| DISABLE_MAIL_NOTIFICATION_ON_SUCCESS                  | If the test result is successful and this parameter is equal to <b>true</b>, the report will not be mailed.    |           |
| SMTP_HOST                   | Sender identifier               |           |
| SMTP_PORT                   | Communication endpoint that defines the routing of email transactions               |           |
| SMTP_USER                   | User of your mail server               |            |
| SMTP_PASSWORD                   | Password of your mail server               |           |
| SMTP_SECURE                   | Encrypt. <br> If your host is for gmail, your value should be true. <br> If your host is for office 365, your value should be false               | true           |
| SMTP_TLS_CIPHERS                   | Are algorithms that help secure network connections that use Transport Layer Security               |    SSLv3        |
| SMTP_SENDER_DISPLAYNAME                   | It is the alias of the transmitter           |            |
| SMTP_RECIPIENTS                   | Recipient report for mail, It can be multiple and separated by  '', ''            |            |

The principal variable is *ENABLE_SMTP_NOTIFICATION*, this variable should be equals to <b>true</b> .

***Example***

```bash
export ENABLE_SMTP_NOTIFICATION=true
export DISABLE_MAIL_NOTIFICATION_ON_SUCCESS=false
export SMTP_HOST=smtp.host.com
export SMTP_PORT=465
export SMTP_USER=changeme
export SMTP_PASSWORD=changeme
export SMTP_SECURE=true
export SMTP_TLS_CIPHERS=SSLv3
export SMTP_RECIPIENTS="user1@gmail.com, user2@outlook.com"
export SMTP_SENDER_DISPLAYNAME=wonka
```

3. Execute the tests.

- If you want to try running the test for this project, you should run

```node
npm run dev
```
- If you want to try running the test for your project that use this library, you should run the script that called it.

**Example of script that call this library**

![image](https://user-images.githubusercontent.com/66818290/218869720-895877ce-1b71-4a88-8337-442ff7ad7318.png)


```node
npm run start
```


## Result

< RESULT EMOJI > <SMTP_SUBJECT>: # suite-identifier -  < uuid > - status: <Failed | Success>

![image](https://user-images.githubusercontent.com/66818290/221718619-ceb58803-6f45-40dd-9384-07318ef21b2f.png)
![image](https://user-images.githubusercontent.com/66818290/221718538-ec56d204-7ca0-4a4a-8eda-90db42e98ce9.png)

## Custom subject on report by mail

If you want to customize its subject, you need to add in your ```testOptions.json``` in the smt object the variable ```customEmailSubjectPattern```

### Example
```json
{
  ...,
  "smtp": {
    ...,
    "customEmailSubjectPattern": "Subject report"
  },
}
```

## Author

<table>
  <tbody>
    <td>
      <img src="https://avatars.githubusercontent.com/u/66818290?s=400&u=d2f95a7497efd7fa830cf96fc2dc01120f27f3c5&v=4" width="100px;"/>
      <br />
      <label><a href="https://github.com/iSkyNavy">Diego Ramos</a></label>
      <br />
    </td>
  </tbody>
</table>



