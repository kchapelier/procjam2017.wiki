Mostly worked on the 2D path generation which will be used as the base to create the 3D mesh of the track for this "racing game". It is roughly a random walker. After multiple experiments the algorithm evolved to follow these rules : 

The generation start in the middle of 2x2 field. At each step the walker decides of an angle to turn to (taking into account its previous direction) and a distance to travel. Several checks are made before committing to this walk. First, any angle too close to 180° is rejected as it would imply that the final 3D mesh would be wrapping on itself (it didn't look good in 2D either and was the cause of most bad generations). Then if the destination is not in out of the field, it has a rather high probability (85%) of being rejected. Finally if the walker is crossing an existing segment, it also has a very high probability (99%) of being rejected. The probabilities of rejection are here to ensure that if the walker traps itself in a corner it can still manage to generate a proper path.

When a predetermined number of segments have been generated, a final closing segment joining the beginning and the end of the path is added. This segment currently don't follow any rules and it can be problematic. This should be fixed one way or another in the following days. Once this is done, the path is translated and rescaled to fit in the [-1, 1] range on both axis.

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/trackprocess1.png)

The segments are then divided in three subsegments in anticipation of the curve generation.

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/trackprocess2.png)

The (almost) final curve is generated with Catmull–Rom splines.

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/trackprocess3.png)

Finally, the path is smoothed to eliminate irregularities and avoid sharp turns.

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/trackprocess4.png)

A slightly more pleasing view of the same track.

![](https://github.com/kchapelier/procjam2017/raw/master/wiki-images/trackprocess5.png)

It would be interesting to use such a view as an in-game minimap (canvas -> WebGL texture).

The path generation currently takes from 8 to 16 ms which is not much given the relatively brute-force approach. It will be offloaded to a WebWorker in the final application anyway.

Most of the tracks generated now seem viable, the only issue being the closing segment.

**Plans for tomorrow :**

* Fix the edge cases related to the closing segments
* Generate the height data on the path (should make sure that the road don't collide on itself at the intersections)
* Generate a name for the track
* Calculate the length of the track
* Calculate the 'normals' of the track which will be used to tilt the road toward the inside of the turns