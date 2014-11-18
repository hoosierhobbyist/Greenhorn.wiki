# Attributes
### Class Level
* ```_list``` - an array of all ```Sprite``` instances
* ```_sortRule``` - determines in what order the sprites should be drawn

### Instance Level
* ```_dis``` - determines how ```this``` sprite should be displayed
    * ```image``` - JavaScript ```Image()``` object
    * ```width``` - width of the imageFile
    * ```height``` - height of the imageFile
    * ```visible``` - boolean to determine if ```this``` sprite is visible
    * ```boundAction``` - determines how ```this``` sprite behaves when it hits a boundary
    * ```context``` - used to render image on canvas
* ```_pos``` - describes the position of ```this``` sprite on screen
    * ```x``` - x position measured in cartesian pixels from center of canvas
    * ```y``` - y position measured in cartesian pixels from center of canvas
    * ```z``` - z level, determines in what order all ```Sprites``` should be drawn
    * ```a``` - angle, measured in radians in the normal way
* ```_mot``` - describes the motion (change in position) of ```this``` sprite on screen
    * ```dx``` - change in x, measured in px/sec
    * ```dy``` - change in y, measured in px/sec
    * ```dz``` - change in z, measured in levels/sec
    * ```da``` - change in a, measured in radians/sec
* ```_acc``` - describes the acceleration (change in motion) of ```this``` sprite on screen
    * ```ddx``` - change in dx, measured in px/sec**2
    * ```ddy``` - change in dy, measured in px/sec**2
    * ```ddz``` - change in dz, measured in levels/sec**2
    * ```dda``` - change in da, measured in radians/sec**2
* ```_borders``` - (may soon be deprecated)
    * ```top``` - the top of the bounding rectangle
    * ```bottom``` - the bottom of the bounding rectangle
    * ```right``` - the right side of the bounding rectangle
    * ```left``` - the left side of the bounding rectangle

# Methods
### Class Level
* ```howMany()``` - returns number of ```Sprite``` instances
* ```getAll(what, excep...)``` - returns an array of ```what```s from all sprites not in ```excep```
* ```setAll(what, to, excep...)``` - ```what = to``` for all sprites not in ```excep```
* ```changeAll(what, step, excep...)``` - ```what += step``` for all sprites not in ```excep```
* ```_drawAll()``` - draw all ```Sprites``` according to ```_sortRule```

### Instance Level
* ```constructor(config)```- return a reference to the newly created ```Sprite```
    * ```config.x``` - the x coordinate (default 0)
    * ```config.y``` - the y coordinate (default 0)
    * ```config.z``` - the z level (default 0)
    * ```config.a``` - the angle in radians (default 0)
    * ```config.dx``` - the rate of change of x (default 0)
    * ```config.dy``` - the rate of change of y (default 0)
    * ```config.dz``` - the rate of change of z (default 0)
    * ```config.da``` - the rate of change of a (default 0)
    * ```config.ddx``` - the rate of change of dx (default 0)
    * ```config.ddy``` - the rate of change of dy (default 0)
    * ```config.ddz``` - the rate of change of dz (default 0)
    * ```config.dda``` - the rate of change of da (default 0)
    * ```config.width``` - the width of the source image (default 64)
    * ```config.height``` - the height of the source image (default 64)
    * ```config.imageFile``` - the url given to ```_dis.image.src``` (default "")
    * ```config.visible``` - determines whether or not ```this``` is visible (default true)
    * ```config.boundAction``` - ```this``` sprite's boundAction (default "WRAP")
* ```get(what)``` - returns ```this.what```
    * ```if 'display' return this._dis```
    * ```if 'position' return this._pos```
    * ```if 'motion' return this._mot```
    * ```if 'acceleration' return this._acc```
    * ```if 'borders' return this._borders```
    * ```if 'imageFile' return this._dis.image.src```
    * ```if 'width' or 'height' return this._dis[what]```
    * ```if 'visible' or 'boundAction' return this._dis[what]```
    * ```if 'x' or 'y' or 'z' or 'a' return this._pos[what]```
    * ```if 'dx' or 'dy' or 'dz' or 'da' return this._mot[what]```
    * ```if 'ddx' or 'ddy' or 'ddz' or 'dda' return this._acc[what]```
    * ```if 'top' or 'bottom' or 'left' or 'right' return this._borders[what]```
    * ```if 'distance' return Math.sqrt(this._pos.x**2 + this._pos.y**2)```
    * ```if 'speed' return Math.sqrt(this._mot.dx**2 + this._mot.dy**2)```
    * ```if 'rate' return Math.sqrt(this._acc.ddx**2 + this._acc.ddy**2)```
    * ```if 'posAngle' return Math.atan2(this._pos.y, this._pos.x)```
    * ```if 'motAngle' return Math.atan2(this._mot.dy, this._mot.dx)```
    * ```if 'accAngle' return Math.atan2(this._acc.ddy, this._acc.ddx)```
    * ```else throw new Error "#{what} is not a get-able Sprite attribute"```
* ```set(what, to)``` - always returns a reference to ```this```
    * ```if 'display' set(k, v) for k, v of to```
    * ```if 'position' set(k, v) for k, v of to```
    * ```if 'motion' set(k, v) for k, v of to```
    * ```if 'acceleration' set(k, v) for k, v of to```
    * ```if 'config' set(k, v) for k, v of to```
    * ```if 'imageFile' this._dis.image.src = to```
    * ```if 'width' or 'height' this._dis[what] = to```
    * ```if 'visible' or 'boundAction' this._dis[what] = to```
    * ```if 'x' or 'y' or 'z' or 'a' this._pos[what] = to```
    * ```if 'dx' or 'dy' or 'dz' or 'da' this._mot[what] = to```
    * ```if 'ddx' or 'ddy' or 'ddz' or 'dda' this._acc[what] = to```
    * ```if 'distance' set x and y to maintain posAngle```
    * ```if 'speed' set dx and dy to maintain motAngle```
    * ```if 'rate' set ddx and ddy to maintain accAngle```
    * ```if 'posAngle' set x and y to maintain distance```
    * ```if 'motAngle' set dx and dy to maintain speed```
    * ```if 'accAngle' set ddx and ddy to maintain rate```
    * ```else throw new Error "#{what} is not a set-able Sprite attribute```
* ```change(what, step)``` - always returns a reference to ```this```
    * ```if 'display' change(k.slice(1), v) for k, v of step```
    * ```if 'position' change(k.slice(1), v) for k, v of step```
    * ```if 'motion' change(k.slice(1), v) for k, v of step```
    * ```if 'acceleration' change(k.slice(1), v) for k, v of step```
    * ```if 'width' or 'height' this._dis[what] += step```
    * ```if 'x' or 'y' or 'z' or 'a' this._pos[what] += step```
    * ```if 'dx' or 'dy' or 'dz' or 'da' this._mot[what] += step```
    * ```if 'ddx' or 'ddy' or 'ddz' or 'dda' this._acc[what] += step```
    * ```if 'distance' change x and y to maintain posAngle```
    * ```if 'speed' change dx and dy to maintain motAngle```
    * ```if 'rate' change ddx and ddy to maintain accAngle```
    * ```if 'posAngle' change x and y to maintain distance```
    * ```if 'motAngle' change dx and dy to maintain speed```
    * ```if 'accAngle' change ddx and ddy to maintain rate```
    * ```else throw new Error "#{what} is not a change-able Sprite attribute```
* ```collidesWith(other)``` - returns true if bounding rectangles overlap
* ```collidesWithMouse()``` - return true if mouse is inside of bounding rectangle
* ```distanceTo(other)``` - return the distance in pixels to ```other```
* ```distanceToMouse()``` - return the distance in pixels to the mouse
* ```angleTo(other)``` - return the angle in radians to ```other```
* ```angleToMouse()``` - return the angle in radians to the mouse
* ```_calcBorders()``` - adjust ```this``` sprite's bounding rectangle
* ```_draw()``` - draw ```this``` sprite on the canvas
* ```_checkBounds()``` - check if ```this``` spite is off screen, and react accordingly
* ```_update()``` - make internal adjustments each frame, is run asynchronously
* ```report()``` - return a string representing all relevant debugging information
* ```log()``` - log ```this.report()``` to the console