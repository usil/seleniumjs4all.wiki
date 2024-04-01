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
export SMTP_PASSWORD="123456"
```