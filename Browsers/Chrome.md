# Chrome + Linux

````
export CHROME_VERSION=110.0.5481.177-1

wget --no-verbose -O /tmp/chrome.deb https://dl.google.com/linux/chrome/deb/pool/main/g/google-chrome-stable/google-chrome-stable_${CHROME_VERSION}_amd64.deb 
apt install -y /tmp/chrome.deb
rm /tmp/chrome.deb
/opt/google/chrome/chrome --version
```

# Get exact past versions

- https://chromereleases.googleblog.com/2023/01/
- 