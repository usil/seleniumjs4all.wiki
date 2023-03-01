If you are running the tests under a linux machine, you could use this Dockerfile 

```
FROM node:16

RUN echo "deb http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list
RUN wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | apt-key add -
RUN apt-get update
RUN apt-get -y install libxpm4 libxrender1 libgtk2.0-0 libnss3 libgconf-2-4
RUN apt-get -y install xvfb gtk2-engines-pixbuf
RUN apt-get -y install xfonts-cyrillic xfonts-100dpi xfonts-75dpi xfonts-base xfonts-scalable
RUN apt-get -y install google-chrome-stable

RUN mkdir -p /usr/src/app
WORKDIR /usr/src/app/
COPY . /usr/src/app

# https://github.com/npm/cli/issues/4896#issuecomment-1130222470
RUN git config --system url."https://github".insteadOf "git://github"
# https://github.com/lovell/sharp/issues/3207#issuecomment-1111837010
ENV npm_config_platform=linux
ENV npm_config_arch=x64

#ENV_VAR_HERE

RUN npm uninstall chromedriver
RUN npm install chromedriver --detect_chromedriver_version
RUN npm install
RUN npm run start
RUN echo "completed"
```

Then, to run the test, you don't need to create the container, just the build

```
docker build --progress=plain -t my-tests .
```