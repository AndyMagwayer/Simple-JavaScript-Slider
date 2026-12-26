# Cloud and rain animation

## Cloud silhouette layering when adding visible drops

In [main.css](main.css), `.cloud::before` shapes the upper cloud with a circle and box-shadow, while `.cloud::after` fills its rounded rectangular body. New drop nodes from [script.js](script.js) live inside the same positioned cloud. When making drops visible in a future code change, inspect their stacking relative to both pseudo-elements and choose explicit layering so drops can emerge below the silhouette without covering its shape.
