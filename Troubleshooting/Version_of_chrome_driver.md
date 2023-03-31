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