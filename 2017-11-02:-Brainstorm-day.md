
My current idea is to make **a racing game**. This was already my initial project for the last Procjam, but I decided against it (and did [inund](http://www.kchapelier.com/inund/) instead) because it seems too challenging. The game will probably feature **futuristic cars** as it will allow me to be "creative" with the physics engine and cut corners when needed. I sure don't want to deal with torque, suspensions, realistic wheel/road friction, etc.

The main challenges will be to generate the path of the track (a top down 2D view of it), to generate the 3D mesh of the track from this path and to make the physics engine. I don't plan to have multiplayer or AI opponents as it would take too much time to do from scratch. It will thus be a time trial. This implies that the physics and the handling of the vehicle must be fun since this will make most of the gameplay. Optionally, for a time trial it would be nice to locally save the best time of the player for a given track (with localstorage) and to have an online leaderboard. The leaderboard idea have some issues though. It should be moderated and I don't have time for that. Plus there would be one leaderboard per track, this would require a way to incentivize the players to play on the same tracks. One way to fix that, would be to scratch the leaderboard idea and instead let players post their times and track seed on Twitter to challenge their followers. This implies that the generation of the tracks should be reproducible. This was (and still is) an issue with [öde](http://www.kchapelier.com/ode/) where the terrain and the position of the buildings would always be the same for a given seed but the structure of the buildings were not.

Regarding physics, it would be based on raycasts. I already experimented with raycasts to retrieve normals at the intersection but it relied on meshes with normals per face, not per vertex. Is it possible in Three.js to have a mesh with normals per faces (for the physics engine) and per vertices (for the rendering) ? Otherwise barycentric interpolation (see [this pdf](https://classes.soe.ucsc.edu/cmps160/Fall10/resources/barycentricInterpolation.pdf) and [this Unity QA](https://answers.unity.com/questions/383804/calculate-uv-coordinates-of-3d-point-on-plane-of-m.html)) should be used to retrieve the normal from the vertices of the intersected triangle. It may be a little bit expensive though.

Regarding the generation of the track, it should probably generate clearly segmented tracks with one gimmick per segment (ie. bumpy/wavy road, long straight line, zig zags, tunnel, etc.). This is how most tracks seem to be constructed in existing arcade games such as NFS2SE/3 and Rollcage Stage II. The beginning of a track should probably be a straight line and/or not a slope.

Ribbon-style tracks would be easier to generate (see https://www.youtube.com/watch?v=AvfPKmrScRI&t=123s and https://www.youtube.com/watch?v=fWul0Fge1DA) but they would probably need static assets outside of the tracks to ground them in space.

The game should, most of the time, try to prevent the player from going/falling off the track by placing a force field on the side of the track. There will no damage system and hard failure state in the game. Grinding the force field should only slightly slow down the player, while hitting it head on should reduce the player speed to almost 0 and make him slightly bounce back. If the player was to fall off the track somehow, the game should reset the vehicle to its last know position.

In order to ensure that the player is not cheating by abusing some bugs we should check that the whole track is being navigated. Numbered checkpoints would distributed at the beginning of each segments. Those checkpoints would be internally represented as cylinder extending infinitely up and down. This would simplify the test to a simple euclidean distance check in 2D. The following logic should be used to ensure that the player is at the correct checkpoint.

```
function enterCheckpoint (checkpoint) {
	if (checkpoint === next_checkpoint) {
	  	current_checkpoint = checkpoint;
	  	next_checkpoint = (current_checkpoint + 1) % checkpoints_number;
	  
	  	if (current_checkpoint === 0) { // beginning of the race
	  		enterNewLap(); // fanfare, update best time, etc.
	  	}
	}
}
```

Here is the tentative key mapping : 

 * **WASD/ZQSD :** Accelerate, turn left, brake, turn right
 * **KL :** Strafe left, strafe right

Strafing would facilitate turns but there should be a downside to them to balance the gameplay.

I also gathered a bunch of [[References]]