
Once this is done, the path is translated and rescaled to fit in the [-1, 1] range on both axis.

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/trackprocess1.png)

The segments are then divided in three subsegments in prevision of the spline generations.

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/trackprocess2.png)

A spline is then generated with Catmull-Rom.

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/trackprocess3.png)

Finally, the path is then smoothed to eliminate irregularities and avoid rough turns.

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/trackprocess4.png)

A slightly more pleasing view of the same track.

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/trackprocess5.png)

It would be interesting to use such a view as an in-game minimap (canvas -> WebGL texture).

**Plans for tomorrow :**

O Fix the edge cases related to the closing segments
O Generate the height data on the path (should make sure that the road don't collide on itself at the intersections)
O Generate a name for the track
O Calculate the length of the track
O Calculate the 'normals' of the track which will be used to tilt the road toward the inside of the turns