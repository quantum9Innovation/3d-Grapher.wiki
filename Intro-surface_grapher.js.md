`surface_grapher.js` is a free, open-sourced program for graphing functions of two variables with a one-dimensional output. At the heart is a function, or multiple functions _f(x,y)_ producing an output _z_ graphed in the 3-dimensional Cartesian plane. 

Regions of _f_ are stitched together and shaded to give the impression of a surface, whether _f_ is continuous or not. If _f_ is not continuous, graph 2 different functions to avoid them getting stitched together. Regions of _f_ which are undefined are by default not graphed.


# Instructions

Below are instructions for getting started with surface_grapher.js:

1. Copy the code and insert onto a new HTML document *<sup>1</sup>
2. Modify `x_Ra` and `y_Ra` (the domain of your viewport) *<sup>2</sup>
3. Change `rotationSpeed`, and add a `refresh` function to refresh the screen
4. If you're up for it ... *<sup>3</sup>
5. Call `graph(f, steps, c1, c2)` and pass in your function _f_, the resolution of the surface *<sup>4</sup>, and two alternating colors *<sup>5</sup>
6. You're all set up and good to go! *<sup>6</sup>


# Side Notes

*<sup>1</sup>Or you could wait for the js lib ... but that might take a while ⌛️ 😟 

*<sup>2</sup>Unfortunately functions cannot have separate domains ... unless you're smart enough to hack the code 👨‍💻 

*<sup>3</sup>Play around with the brightness function (return a number from 0 to 1—dark to bright)

*<sup>4</sup>Graphed from a `steps*steps` _xy_ plane

*<sup>5</sup>You'll see what that does ... 😁 🏁 

*<sup>6</sup>Phew ... 😌 