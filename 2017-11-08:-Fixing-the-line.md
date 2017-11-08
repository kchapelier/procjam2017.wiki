The objective of the day was to fix intersections of the path and make sure the closing segment follow the same rules as the rest of the path.

* Do not allow intersections, if after 20 successive tries generates an intersection, reset the generation.
* If the closing segment has an intersection with the path, reset the generation.
* Check the angle of the closing segment with the previous and the first segments if it is too acute, reset the generation.

This is a pretty heavy-handed approach but since the generation is based on a random walker, it cannot be avoided.

Another issue in the generation I wanted to address was that, while the mesh did not generate intersection, it could generate a path so tight that the extruded road would merge. The algorithm I used to fix this was to check the distance between each points of the path and move them away from each other (while ignoring the direct siblings). Funnily enough this generated accidental [differential lines](http://inconvergent.net/generative/differential-line/) as seen below.

Original path:

@

Treated path:

@

The parameters of the algorithm were tweaked to avoid this bulbous effect.

Some shots of the 3D road with a shader applied.

@

@