# One click usage

## Requirements

- nodejs >= 16
- Google Chrome 110.0.5481.177-1 ( Desktop and Docker)
- Chromium <= 110.0.5481 ( Windows )

## Config

```
- Config your browserOptions.json
- Config your testOptions.json
```

## Chrome & Linux

```bash
npm uninstall chromedriver
npm install chromedriver --detect_chromedriver_version
npm install
npm run start
```

## Chromium & Windows

- List of chromium versions to download https://chromium.cypress.io/
<br> ```2023 March : Recommended version 110.0.5481.0 ```
download link  https://www.googleapis.com/download/storage/v1/b/chromium-browser-snapshots/o/Win_x64%2F1084030%2Fmini_installer.exe?generation=1671148246685015&alt=media
```bash
npm uninstall chromedriver
npm install chromedriver --include_chromium --detect_chromedriver_version
npm install
npm run start
```

## Docker & Chrome

Add the required variables in this line **#ENV_VAR_HERE** of Dockerfile in format `ENV foo=bar` 

```
docker build --progress=plain -t seleniumjs4all-demo-selenium-automations-nodejs .
```