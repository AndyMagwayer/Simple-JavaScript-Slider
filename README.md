# Simple-JavaScript-Slider

Source: [entry page](index.html).


## Guard cleanup if a drop has already been removed

[script.js](script.js) schedules `cloud.removeChild(e)` for each new node. If a future animation removes a drop immediately on completion or a reset clears the children before the two-second timeout, that callback would attempt to remove a node no longer in `cloud`. Test clearing the cloud while callbacks are outstanding; use an idempotent removal or check the parent in a future implementation.
