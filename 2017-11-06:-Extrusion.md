While the extrusion of the path as a straight road turned out to be fairly simple with the previously calculated 'normals', tilting it was much more difficult. The smoothing process of the 'curvature' had to be modified to make sure that the curvature is at 0 when its direction (left/right) changes and if the tilting is too pronounced the road gets clearly distorted (its width increase). The whole thing is kind of a hack to be honest. The extrusion algorithm was written from scratch without any vector/geometry library so it is still pretty nice to have it working at all, but I would have liked to be able apply more extreme tilting to make the time trial races more dynamic. Also it's now clear to me that I won't be able to generate roads with multiple paths, etc., in the allocated time.

First test

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/extrusion01.png)

Second test

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/extrusion02.png)

First try at adding tilting (for the laughs)

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/extrusion03.png)

Second try

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/extrusion04.png)

Same algorithm as the second try but with tweaked curvature smoothing.

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/extrusion05.png)

The generated geometry is currently non-indexed. Modifying it to generate an indexed geometry will probably be one of my goal once the gameplay is fully prototyped, unless the faceted aspect of the road actually looks good with shaders applied.

Next is fixing the lingering issues in the path generation then I'll finally be able to work on the gameplay, the assets around the road and the graphics (I've been reading a little on atmospheric perspective maybe I'll try to do something with that).