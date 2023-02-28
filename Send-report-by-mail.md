If you want to send mail with the generated report when you execute your tests, you need ...

## Steps
1. Create testOptions.json file.

Example in `testOptions.json` file

```json
{
  "files": [],
  "virtualUserMultiplier": 1,
  "reportWeb":true,
  "reportMode": "staticDeep",
  "columnNames": ["enterprise", "feature", "scenario"],
  "smtp": {
    "enableSmtpNotification": "${ENABLE_SMTP_NOTIFICATION}",
    "smtpHost": "${SMTP_HOST}",
    "smtpPort": "${SMTP_PORT}",
    "smtpUser": "${SMTP_USER}",
    "smtpPassword": "${SMTP_PASSWORD}",
    "smtpSecure": "${SMTP_SECURE}",
    "smtpTlsCiphers": "${SMTP_TLS_CIPHERS}",
    "smtpSenderDisplayname": "${SMTP_SENDER_DISPLAYNAME}",
    "smtpRecipients": "${SMTP_RECIPIENTS}",
    "smtpSubject": "${SMTP_SUBJECT}"
  },
  "virtualUserSuites": [
    {
      "skip": false,
      "identifier": "first-test",
      "files": [],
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
| SMTP_HOST                   | Sender identifier               |           |
| SMTP_PORT                   | Communication endpoint that defines the routing of email transactions               |           |
| SMTP_USER                   | User of your mail server               |            |
| SMTP_PASSWORD                   | Password of your mail server               |           |
| SMTP_SECURE                   | Encrypt. <br> If your host is for gmail, your value should be true. <br> If your host is for office 365, your value should be false               | true           |
| SMTP_TLS_CIPHERS                   | Are algorithms that help secure network connections that use Transport Layer Security               |    SSLv3        |
| SMTP_SENDER_DISPLAYNAME                   | It is the alias of the transmitter           |            |
| SMTP_RECIPIENTS                   | Recipient report for mail, It can be multiple and separated by  '', ''            |            |
| SMTP_SUBJECT                  | Subject of mail           |   Selenium Reporter         |

The principal variable is *ENABLE_SMTP_NOTIFICATION*, this variable should be equals to <b>true</b> .

***Example***

```bash
export ENABLE_SMTP_NOTIFICATION=true
export SMTP_HOST=smtp.host.com
export SMTP_PORT=465
export SMTP_USER=changeme
export SMTP_PASSWORD=changeme
export SMTP_SECURE=true
export SMTP_TLS_CIPHERS=SSLv3
export SMTP_RECIPIENTS="user1@gmail.com, user2@outlook.com"
export SMTP_SUBJECT="Selenium Report"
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

<SMTP_SUBJECT>: # suite-identifier -  < uuid > - status: <Failed | Success>

![image](https://user-images.githubusercontent.com/66818290/218867781-ce1e5e11-21ed-4f1d-9bbb-7afb959f8bfb.png)

![image](https://user-images.githubusercontent.com/66818290/218867874-c4c30ce8-2d3a-4dc7-9fa0-f405fd3060c4.png)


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



