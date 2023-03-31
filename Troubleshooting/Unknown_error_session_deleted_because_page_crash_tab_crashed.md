# UnknownError: session deleted because of page crash from tab crashed

When I run with docker, I got this error

If you see this message of error in your log, this may be due to the lack of the "--disable-dev-shm-usage" argument in your browserOptions.json.

![image](https://user-images.githubusercontent.com/66818290/229228790-0f217906-ed9f-48e8-80d0-7554e7e63b0f.png)


Another possible cause of this error is that your /dev/shm has too little space given.

## Reference

https://github.com/elgalu/docker-selenium/issues/20