# Animator_Extension

My extensions are going to be two parts to make two new interesting patterns: a Sierpinski triangle toggle button 
that animates a fractal of nested triangles, and a Kaleidoscope that repeats anything on the canvas around its center. 
The idea is that they work together to create the image if you looked through a kaleidoscope.

# Part 1: Sierpinski mode
The Sierpinski triangle is a fractal made of triangles nested inside each other. Joining the midpoints of a triangle's 
three sides splits it into and upside-down triangle in the middle and three half-size triangles in its corners. 
Doing the same inside each corner triangle, and again inside their corners, gives a pattern that looks the same at every scale. 
My extension will add it to Animator as a "Sierpinski" mode through a toggleable button which instantly transports the drawing into a
Sierpenski triangle and its animation shows how the fractal is built, one level at a time with different colors to denote depth levels. 
The depth of the triangle should be changeable given by the same slider as the previous drawings except it is reutilized for depth 
specifically for the Sierpenski. 
The user's code is never changed. While the mode is on, the user can keep editing their drawing like normal and the edits should still save.

# Part 2: Kaleidoscope
A "Symmetry" parameter determines how many rotational symmetry images to create and of the drawing to show.
With a setting of N, the canvas should show N copies, each rotated a further 360 / N degrees around the center of the drawing 
(the middle of the box around all of its points), so the pattern stays centered on whatever is drawn. 
A setting of 1 would just be the original drawing. It should also work on both the user-created drawings and on the 
Sierpinski triangle mode as well for any of the examples alike. The triangle keeps its per-level colors, so its nesting is still visible.

To implement, in app.gleam, the model should incorporate a sierpinski and a symmetry count, with Sierpinski and Symmetry messages, the 
Sierpinski button and the Symmetry slider. The drawing sent to the canvas is either the fractal or 
the user's paths depending on which toggle the button has pressed, then passed through the kaleidoscope (with 1 denoting no rotational symmetry). 
Point, Line, Path, the parser and the evaluator are unchanged, so existing drawings and tests are unaffected.
