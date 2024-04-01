In case of sensitive data like smtp password or  web credentials, it can be obtained directly from the environment variables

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

Just expose or inject them before the test execution. Linux sample:

```
export API_KEY="changeme"
export ENABLE_SMTP_NOTIFICATION=true
export DISABLE_MAIL_NOTIFICATION_ON_SUCCESS=false
export SMTP_HOST=smtp.chageme.com
export SMTP_PORT=465
export SMTP_USER=changeme@server
export SMTP_PASSWORD=changeme
export SMTP_SECURE=true
export SMTP_TLS_CIPHERS=SSLv3
export SMTP_RECIPIENTS=recipient@server
```