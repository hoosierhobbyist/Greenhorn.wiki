## Attributes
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

## Methods
### Class Level
* ```howMany()``` - returns number of ```Sprite``` instances
* ```getAll(what, excep...)``` - returns an array of ```what```s from all sprites not in ```excep```
* ```setAll(what, to, excep...)``` - ```what = to``` for all sprites not in ```excep```
* ```changeAll(what, step, excep...)``` - ```what += step``` for all sprites not in ```excep```
* ```_drawAll()``` - draw all ```Sprites``` according to ```_sortRule```