# Chromium

Due to chrome has not an option to download old releases and  chromedriver is not always synchronized with chrome, you can use Chromiun instead of chrome.

Use these links to download a chromiun version related to the chromedriver  version

- https://chromium.woolyss.com/download/en/

And then

```bash
npm uninstall chromedriver
npm install chromedriver --include_chromium --detect_chromedriver_version
npm install
npm run start
```