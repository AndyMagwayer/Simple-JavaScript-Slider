# Simple-JavaScript-Slider

Browser prototype. Source: [index.html](index.html), [main.css](main.css), [script.js](script.js).

## Stop the rain when removing the component

[script.js](script.js) starts a repeating timer and each drop schedules its own removal. The demo does not expose a teardown function. When embedding it on a page that mounts and unmounts the cloud, retain and cancel the interval and account for outstanding drop callbacks; hiding the cloud alone does not stop work.
