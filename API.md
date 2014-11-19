# class Greenhorn
## Attributes
* ```_elmnts``` - all of the engine elements
    * ```main``` - a div to hold all other elements
    * ```title``` - an h2 element to display the game's name
    * ```leftPanel``` - a div used to optionally display useful information
    * ```canvas``` - a canvas element used to draw images in interesting ways
    * ```rightPanel``` - a div used to optionally display useful information
    * ```bottomPanel``` - a div used to optionally display useful information

## Methods
* ```getMouseX()``` - return the x position of the mouse on ```this._elmnts.canvas```
* ```getMouseY()``` - return the y position of the mouse on ```this._elmnts.canvas```
* ```getBound(side)``` - return ```this._elmnts.canvas``` bounds (cartessian style)
* ```get(elmnt, attr)``` - return ```this._elmnts[elmnt]``` or ```this._elmnts[elmnt][attr]```
* ```set(elmnt, attr, what)``` - ```this._elmnts[elmnt][attr] = what```
* ```addButton(where, label, style, whenClicked)``` - add a button to one of the panels
* ```start()``` - start the engine (mandatory, should be called in ```document.body.onload```)
* ```stop()``` - stop the engine
* ```clear()``` - clear ```this._elmnts.canvas```, happens once per frame
* ```hide()``` - hide ```this._elmnts.main```
* ```show()``` - show ```this._elmnts.main```
* ```hideCursor()``` - hide the cursor when it is over ```this._elmnts.canvas```
* ```showCursor()``` - show the cursor when it is over ```this._elmnts.canvas```

##Notes
Notes? You want NOTES?! What do you think I am, responsible?