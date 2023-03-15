# UnknownError: session deleted because of page crash from tab crashed

When I run with docker, I got this error

If you see this message of error in your log, this may be due to the lack of the "--disable-dev-shm-usage" argument in your browserOptions.json.

![image](https://user-images.githubusercontent.com/66818290/222260005-2fb132d9-cd89-4e58-b6b4-b9aef46ab623.png)


Another possible cause of this error is that your /dev/shm has too little space given.

## Reference

https://github.com/elgalu/docker-selenium/issues/20

# This version of ChromeDriver only supports Chrome version 109

If you have this error:

```
SessionNotCreatedError: session not created: This version of ChromeDriver only supports Chrome version 109
```

No matter if you are using operative system with UI or a linux server, the problem is due to a incompatibility between your chrome browser and the chrome selenium driver.

To fix it, choose a specific version instead to install the latest chrome version

https://unix.stackexchange.com/a/590412

The following install the latest chrome version (cause of error)

```
# https://unix.stackexchange.com/questions/233185/install-older-versions-of-google-chrome-stable-on-ubuntu-14-10
RUN echo "deb http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list
RUN wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | apt-key add -
RUN apt-get -y install google-chrome-stable
RUN /opt/google/chrome/chrome --version
```

The following install a specific version

```
env CHROME_VERSION=110.0.5481.177-1
RUN wget --no-verbose -O /tmp/chrome.deb https://dl.google.com/linux/chrome/deb/pool/main/g/google-chrome-stable/google-chrome-stable_${CHROME_VERSION}_amd64.deb 
RUN apt install -y /tmp/chrome.deb
RUN rm /tmp/chrome.deb
```

# WebDriverError: unknown error: cannot find Chrome binary

Usually for windows users. To fix it add the **setChromeBinaryPath** to the **browserOptions.json** 

```
{
  "options": {
    "addArguments": [
      "--log-level=1",
      "--no-sandbox",
      "--disable-gpu",
      "--disable-dev-shm-usage",
      "--headless",
      "--window-size=2200,1600"
    ],
    "setChromeBinaryPath": "C:\\Users\\Usuario\\AppData\\Local\\Chromium\\Application\\chrome.exe"
  }
}
```