# Simple-JavaScript-Slider

Cloud-and-rain DOM animation exercise. [HTML](index.html) · [CSS](main.css) · [JS](script.js).

## Diagnose invisible created drops

`rain()` appends a `div.drop` to `.cloud` in `script.js`. The checked-in `main.css` ends with an incomplete `.container` selector and has no `.drop` styling. In a local preview, use DevTools to distinguish a growing set of DOM nodes from visibly falling particles: a node without dimensions or background can be present but invisible. To complete the effect in a separate code change, define the drop appearance and movement before changing creation frequency.
