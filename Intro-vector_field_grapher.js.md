`vector_field_grapher.js` is a free, open-sourced program for graphing functions of two variables with a one-dimensional output. At the heart is a function, or multiple functions _f(x,y,z)_ producing an output set _{x,y,z}_ graphed in the 3-dimensional Cartesian plane as a vector field. 

Vectors are artificially scaled down in magnitude and color coded on a blending scale from blue→green→red (low→high). The blending algorithm can also be modified (see [4]). The arrows on the vectors are scaled to take up 20% of the vectors' length.


# Instructions

Below are instructions for getting started with vector_field_grapher.js:

1. Copy the code and insert onto a new HTML document *<sup>1</sup>
2. Modify `x_Ra`, `y_Ra`, `z_Ra` (the domain of your viewport) *<sup>2</sup>
3. Change `rotationSpeed`*<sup>3</sup>, and add a `refresh` function to refresh the screen
4. If you're up for it ... *<sup>4</sup>
5. Call `graph(f)` and pass in your function _f_
6. You're all set up and good to go! *<sup>5</sup>


# Side Notes

*<sup>1</sup>Or you could wait for the js lib ... but that might take a while ⌛️ 😟 

*<sup>2</sup>Unfortunately functions cannot have separate domains ... unless you're smart enough to hack the code 👨‍💻 

*<sup>3</sup>And like a ton more variables ... we recommend to just keep things as is for now 🌴 

*<sup>4</sup>Play around with the brightness, blend, and mini functions (see note [3])

*<sup>6</sup>Phew ... 😌 