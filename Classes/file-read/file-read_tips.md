# File Read — Tips

1 tips, payloads and methodology notes.

## Arbitrary file read through file:// in headless browsers: view-source, downloads and the upload trick

When an app lets you control a URL that a headless browser (Playwright/Selenium/Puppeteer) loads, try `file:///etc/passwd` - but expect two dead ends and know the fixes. (1) A directory listing renders as an empty screenshot: prefix with `view-source:file:///etc/` to get the listing as HTML (works when `file://` passes the sanitiser, since `view-source:` usually passes with it). (2) A file that the browser wants to download (`.yml`, `.json`, most text configs) renders as an empty page: if you only control the loaded page you are stuck, but if you control the test script or the page can host a form, serve a page with `<input type=file>` + submit, then use the automation API to set the file input to the local path (`page.setInputFiles('input[type=file]', '/etc/passwd')`) and upload it back to a listener - or use FileReader inside the page to read the picked file and POST it out. Grab `/proc/self/environ`, cloud metadata (`http://169.254.169.254/latest/meta-data/`), app configs and SSH keys; treat any user-controlled URL rendered by a headless browser as SSRF-with-local-read.

> Source: https://medium.com/@woff/arbitrary-file-read-tricks-with-headless-browsers-eeebc2d9e5c8
