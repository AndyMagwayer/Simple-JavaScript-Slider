# Simple-JavaScript-Slider

Source: [entry page](index.html).

## Check small-view cloud width

[main.css](main.css) uses a 320px-wide cloud with a 110px pseudo-element and an offset box shadow to shape the upper silhouette. For a narrow embeddable version, test at 280px and examine both the cloud body and upper shadow before scaling: changing only the width can leave decorative arcs at their original pixel positions. Scale dimensions and offsets together.
