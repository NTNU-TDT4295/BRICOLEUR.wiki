# TODO
do this

## Overview
To determine if there is an object within the camera's view and if it is moving, it is a multi-step process. First of all, we will find out if there is an object in the picture. This is done by using filters on the image data to remove much unnecessary information - we do not care about the texture, color, etc. on the object as long as we can easily see that it is a distinct object. This prevents the possibility that the rest of the program considers the object as several small parts, rather than a whole.

### TODO
Explain what happens after we find objects

## Image processing
### TODO
Explain openCV, what filters are used and how they work.
Explain that they are suitable for running on FPGA?

## Rating of objects
### TODO
Explain how we decide what object we look at (heuristics), pros & cons of each choice. When we have an object, how do we decide that it is moving? (Area, Comparison with previous picture)