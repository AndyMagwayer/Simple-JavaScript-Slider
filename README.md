# Simple-JavaScript-Slider

Browser prototype. Source: [index.html](index.html), [main.css](main.css), [script.js](script.js).

## The DOM count depends on lifetime as well as frequency

[script.js](script.js) starts one drop roughly every 20 ms and removes each after 2,000 ms. With uninterrupted timers that is roughly 100 simultaneous elements, not a fixed particle pool. Measure the live count when increasing visual density; changing the lifetime also changes DOM load.
