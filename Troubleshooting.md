# UnknownError: session deleted because of page crash from tab crashed

When I run with docker, I got this error

If you see this message of error in your log, this may be due to the lack of the "--disable-dev-shm-usage" argument in your browserOptions.json.

![image](https://user-images.githubusercontent.com/66818290/222260005-2fb132d9-cd89-4e58-b6b4-b9aef46ab623.png)


Another possible cause of this error is that your /dev/shm has too little space given.

## Reference

https://github.com/elgalu/docker-selenium/issues/20

