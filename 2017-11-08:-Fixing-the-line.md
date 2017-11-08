The objective of the day was to fix intersections of the path and make sure the closing segment follow the same rules as the rest of the path.

* Do not allow intersections, if after 20 successive tries generates an intersection, reset the generation.
* If the closing segment has an intersection with the path, reset the generation.
* Check the angle of the closing segment with the previous and the first segments if it is too acute, reset the generation.

This is a pretty heavy-handed approach but since the generation is based on a random walker, it cannot be avoided.

Another issue in the generation I wanted to address was that, while the mesh did not generate intersection, it could generate a path so tight that the extruded road would merge. The algorithm I used to fix this was to check the distance between each points of the generated catmull-rom splines and move them away from each other (while ignoring the direct siblings). Funnily enough this generated accidental [differential lines](http://inconvergent.net/generative/differential-line/) as seen below.

Original path:

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/pathdifferential01.png)

Treated path:

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/pathdifferential02.png)

The parameters of the algorithm were tweaked to avoid this bulbous effect.

An alternative to that would have been to not only check if there is an intersection while generating the initial segments but also make sure they are not too close to each other. But I wanted to try this point-to-point algorithm to see how it would behave.

**The good news is that now all the generated paths should be viable.**

---

I also started to played around with the graphics. Here are some shots of the 3D road with a shader applied.

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/pathshader01.png)

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/pathshader02.png)