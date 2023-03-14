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