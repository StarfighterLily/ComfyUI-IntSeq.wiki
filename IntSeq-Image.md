# ---IntSeq Image:
### Create an image from a sequence. Useful for generating masks, various img2img generation, or to encode into a latent.

***
Width - specify the width of the image
***
Height - specify the height of the image
***
Sequence - really shouldn't need to tell you at this point ;)
***
Method - how the sequence should be visualized
* RGB - each value is a pixel, color determined by color_offset, starting from the top-left corner. Sequences shorter than pixel range will be repeated to fill the image. Set color_offset to 0 for grayscale.
* Angle and Length - draws lines, whose length and angle is determined by the first two values in the sequence and the length/angle_scale multipliers
* Run and Turn - same as Angle and Length, but a bit different
* Meander - each value is a pixel that moves in a direction determined by the value, for a length determined by length_scale.
* cellular_automaton - each value is a cell, starting from the top-left corner and repeating across the width as needed. Each cell's state on the subsequent rows is determined by the rule parameter and the immediate 3 neighbors up-left, up, and up-right.
***
Rule - Used for the cellular_automaton method.
***
Color_offset - determines the color of the pixel in RGB
***
Value_min - remaps the sequence to this lowest number
***
Value_max - remaps the sequence to this highest number
***
Red_min - as value, for red
***
Red_max - as value, for red
***
Green_min - as value, for green
***
Green_max - as value, for green
***
Blue_min - as value, for blue
***
Blue_max - as value, for blue
***
Angle_scale - determines how much angle should be applied for Angle/Length or Run/Turn method
***
Length_scale - determines how much length should be applied for Angle/Length, Run/Turn, and Meander method
***
Line_width - determines how wide the line should be applied for Angle/Length or Run/Turn method
***
Start_x - specify the horizontal starting point for all modes but RGB/grayscale
***
Start_y - specify the verical starting point for all modes but RGB/grayscale
***
Boundary_behavior - how to deal with drawing off the image edges
* Clamp - hard boundary, nothing offscreen
* Wrap - offscreen draing wraps around to the other side
* Bounce - bounce off the edge back into the imagebounds
* None - no boundary
***