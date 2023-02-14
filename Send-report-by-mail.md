# Send report by mail

If you want to send mail with the generated report when you execute your tests, you need ...

## Steps
1. Export the next variables:

| Variable                             | Description                                    | Default Value |
| ------------------------------------ | ---------------------------------------------- | ------------- |
| SEND_REPORT                  | If you want to send mail with report, this variable should be equals to <b>send</b>               |           |
| SMTP_HOST                   | Sender identifier               |           |
| SMTP_PORT                   | Communication endpoint that defines the routing of email transactions               |           |
| SMTP_USER                   | User of your mail server               |            |
| SMTP_PASSWORD                   | Password of your mail server               |           |
| SMTP_SECURE                   | Encrypt. <br> If your host is for gmail, your value should be true. <br> If your host is for office 365, your value should be false               | true           |
| SMTP_TLS_CIPHERS                   | Are algorithms that help secure network connections that use Transport Layer Security               |    SSLv3        |
| SMTP_FROM_ALIAS                   | Should be able equal to the value of SMTP_USER           |            |
| SMTP_TO                   | Recipient report for mail           |            |
| SMTP_SUBJECT                  | Subject of mail           |   Selenium Reporter         |

The principal variable is *SEND_REPORT*, this variable should be equals to <b>send</b>

## Result




