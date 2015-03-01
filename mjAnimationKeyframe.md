mjKeyframe:s can modify positions and rotations (no scaling for now, but possible to implement at a later stage).
To _not_ modify either one of those aspects, either the rotationAnimTypes[0] or the displacementAnimTypes[0] needs to be set to **KEYFRAMETYPE_IGNORE**. 

Note: rotationAnimTypes and displacementAnimTypes might be simplified to not be an array, since it doesn't seem very coherent to have a quadratic animation for the _y_ coordinates and a linear for _x_. 

Tags:FIXME, animation, keyframes