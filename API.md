# Environment Object
The environment object, `env`, is a global collection of settings and defaults which can be manipulated by the user making the entire library as customizable as is humanly possible. Anything contained in {} below is the default value before modifications.

## Defaults
* `env` - attaches itself to the `window` object
    * `FRAME_RATE` - measured in frames/sec {25}
    * `BODY_BACKGROUND_COLOR` - {"goldenrod"}
    * `ENGINE_LEFT_PANEL` - {"LEFT PANEL"}
    * `ENGINE_RIGHT_PANEL` - {"RIGHT PANEL"}
    * `ENGINE_BOTTOM_PANEL` - {"BOTTOM PANEL"}
    * `ENGINE_CANVAS_COLOR` - {"black"}
    * `ENGINE_BACKGROUND_COLOR` - {"darkgreen"}
    * `IMAGE_PATH` - common path to image files {""}
    * `SPRITE_DEFAULT_CONFIG` - assigned to `new Sprite()` if not provided by user
        * `x` - the x-coordinate {0}
        * `y` - the y-coordinate {0}
        * `z` - the z-level {0}
        * `a` - the angle in radians {0}
        * `dx` - the per second change in `x` {0}
        * `dy` - the per second change in `y` {0}
        * `dz` - the per second change in `z` {0}
        * `da` - the per second change in `a` {0}
        * `ddx` - the per second change in `dx` {0}
        * `ddy` - the per second change in `dy` {0}
        * `ddz` - the per second change in `dz` {0}
        * `dda` - the per second change in `da` {0}
        * `width` - the displayed width {64}
        * `height` - the displayed height {64}
        * `imageFile` - the source image file {""}
        * `visible` - the default `Sprite` visibility {true}
        * `boundAction` - the default `Sprite` boundary action {"WRAP"}
    * `TEXT_BOX_DEFAULT_CONFIG` - assigned to `new TextBox()` if not provided by user
        * `z` - the z-level {-1}
        * `text` - the default text to be displayed {"\*-TextBox-\*"}
        * `align` - the text alignment {"center"}
        * `backgroundColor` - {"black"}
        * `backgroundAlpha` - {1.0}
        * `backgroundVisible` - {true}
        * `borderSize` - {5}
        * `borderColor` - {"white"}
        * `borderAlpha` - {1.0}
        * `borderVisible` - {true}
        * `fontName` - {"Arial"}
        * `fontSize` - {8}
        * `fontColor` - {"white"}
        * `fontAlpha` - {1.0}
        * `marginsTop` - {5}
        * `marginsBottom` - {5}
        * `marginsRight` - {5}
        * `marginsLeft` - {5}
    * `ANISPRITE_DEFAULT_CONFIG` - assigned to `new AniSprite()` if not provided by the user
        * `cellWidth` - the width of each cell in the sprite sheet {32}
        * `cellHeight` - the height of each cell in the sprite sheet {32}
        * `frameRate` - measured in frames/sec {5}
        * `numFrames` - the number of frames in each animation cycle
    * `SOUND_PATH` - common path to sound files {""}
    * `USE_AUDIO_TAG` - determines if a DOM `<audio>` tag or the Web Audio API is used {false}
    * `SOUND_DEFAULT_CONFIG` - assigned to `new Sound()` if not provided by the user
        * `url` - the path to a sound file {""}
        * `playOnLoad` - determines if a sound should be played immediately {false}
    * `TIMER_START_ON_CONSTRUCTION` - {true}
    * `BUTTON_DEFAULT_LABEL` - {"Launch the missiles!"}

# class Greenhorn
The Greenhorn class is the engine itself. It's job is to manage all of the HTML DOM elements that make the engine work and also to provide a `context` for all instances of `Sprite` to use to render themselves. There is no reason to instantiate this class with something like `var dontDoThis = new Greenhorn();`. All attributes and methods exist on the class level and can be considered `static`-ish.

## Attributes
* `_elmnts` - all of the engine elements
    * `main` - a div to hold all other elements
    * `title` - an h2 element to display the game's name
    * `leftPanel` - a div used to optionally display useful information
    * `canvas` - a canvas element used to draw images in interesting ways
    * `rightPanel` - a div used to optionally display useful information
    * `bottomPanel` - a div used to optionally display useful information

## Methods
* `getMouseX()` - return the x position of the mouse on `this._elmnts.canvas`
* `getMouseY()` - return the y position of the mouse on `this._elmnts.canvas`
* `get(elmnt, attr)` - return `this._elmnts[elmnt]` or `this._elmnts[elmnt][attr]`
* `set(elmnt, attr, what)` - `this._elmnts[elmnt][attr] = what`
* `addButton(where, label, style, whenClicked)` - add a button to one of the panels
* `start()` - start the engine (mandatory, should be called in `document.body.onload`)
* `stop()` - stop the engine
* `clear()` - clear `this._elmnts.canvas`, happens once per frame
* `hide()` - hide `this._elmnts.main`
* `show()` - show `this._elmnts.main`
* `hideCursor()` - hide the cursor when it is over `this._elmnts.canvas`
* `showCursor()` - show the cursor when it is over `this._elmnts.canvas`

##Notes
Notes? You want NOTES?! What do you think I am, responsible?

# class Sprite
The `Sprite` class is the heart and soul of this library. It is responsible for providing a basic framework that all instances and instances of derived classes can use to display themselves on the canvas, and use to interact with the mouse, keyboard, and other sprites in interesting ways. The `Sprite` class itself keeps track of all instances and uses it's `_sortRule` to draw them all in order once per frame.

## Attributes
### Class Level
* `_list` - an array of all `Sprite` instances
* `_sortRule` - determines in what order the sprites should be drawn

### Instance Level
* `_dis` - determines how `this` sprite should be displayed
    * `image` - JavaScript `Image()` object
    * `width` - width of the imageFile
    * `height` - height of the imageFile
    * `visible` - boolean to determine if `this` sprite is visible
    * `boundAction` - determines how `this` sprite behaves when it hits a boundary
    * `context` - used to render image on canvas
* `_pos` - describes the position of `this` sprite on screen
    * `x` - x position measured in cartesian pixels from center of canvas
    * `y` - y position measured in cartesian pixels from center of canvas
    * `z` - z level, determines in what order all `Sprites` should be drawn
    * `a` - angle, measured in radians in the normal way
* `_mot` - describes the motion (change in position) of `this` sprite on screen
    * `dx` - change in x, measured in px/sec
    * `dy` - change in y, measured in px/sec
    * `dz` - change in z, measured in levels/sec
    * `da` - change in a, measured in radians/sec
* `_acc` - describes the acceleration (change in motion) of `this` sprite on screen
    * `ddx` - change in dx, measured in px/sec**2
    * `ddy` - change in dy, measured in px/sec**2
    * `ddz` - change in dz, measured in levels/sec**2
    * `dda` - change in da, measured in radians/sec**2

## Methods
### Class Level
* `howMany()` - returns number of `Sprite` instances
* `getAll(what, excep...)` - returns an array of `what`s from all sprites not in `excep`
* `setAll(what, to, excep...)` - `what = to` for all sprites not in `excep`
* `changeAll(what, step, excep...)` - `what += step` for all sprites not in `excep`
* `_drawAll()` - draw all `Sprites` according to `_sortRule`

### Instance Level
* `constructor(config)`- return a reference to the newly created `Sprite`
* `get(what)` - returns `this.what`
* `set(what, to)` - `this.what = to` returns a reference to `this`
* `change(what, step)` - `this.what += step` returns a reference to `this`
* `collidesWith(other)` - returns `true` if bounding rectangles overlap
* `collidesWithMouse()` - return `true` if mouse is inside of bounding rectangle
* `distanceTo(other)` - return the distance in pixels to `other`
* `distanceToMouse()` - return the distance in pixels to the mouse
* `angleTo(other)` - return the angle in radians to `other`
* `angleToMouse()` - return the angle in radians to the mouse
* `_draw()` - draw `this` sprite on the canvas, called once per frame
* `_update()` - make internal adjustments each frame, is run asynchronously
* `report()` - return a string representing all relevant debugging information
* `log()` - log `this.report()` to the console

## Notes
### Construction
The sprite class accepts a configuration object as it's single parameter. The user does not have to provide every single expected value, as anything not provided will be filled in by `env.SPRITE_DEFAULT_CONFIG` before construction. The acceptable parameters are as follow, anything else will throw an exception:
* `x`
* `y`
* `z`
* `a`
* `dx`
* `dy`
* `dz`
* `da`
* `ddx`
* `ddy`
* `ddz`
* `dda`
* `width`
* `height`
* `imageFile`
* `visible`
* `boundAction`

Of these, only `imageFile` is 100% required. Without an image to draw, the engine will crash. To see what the defaults are, checkout the documentation on `env.SPRITE_DEFAULT_CONFIG` at the top of this page.

### Getting
The `Sprite` object has a single `get` method which accepts a string parameter telling the `Sprite` what it is you would like to `get`. The acceptable strings are as follows, anything else will throw an exception:
* `'display'` - the entire `_dis` object
* `'position'` - the entire `_pos` object
* `'motion'` - the entire `_mot` object
* `'acceleration'` - the entire `_acc` object
* `'imageFile'` - `this._dis.image.src`
* `'width'` - `this._dis.width`
* `'height'` - `this._dis.height`
* `'visible'` - `this._dis.visible`
* `'boundAction'` - `this._dis.boundAction`
* `'x'` - `this._pos.x`
* `'y'` - `this._pos.y`
* `'z'` - `this._pos.z`
* `'a'` - `this._pos.a`
* `'dx'` - `this._mot.dx`
* `'dy'` - `this._mot.dy`
* `'dz'` - `this._mot.dz`
* `'da'` - `this._mot.da`
* `'ddx'` - `this._acc.ddx`
* `'ddy'` - `this._acc.ddy`
* `'ddz'` - `this._acc.ddz`
* `'dda'` - `this._acc.dda`
* `'top'` - the top border of the bounding rectangle
* `'bottom'` - the bottom border of the bounding rectangle
* `'right'` - the right border of the bounding rectangle
* `'left'` - the left border of the bounding rectangle
* `'distance'` - the distance of `this` in pixels from the centered canvas origin
* `'speed'` - the speed in pixels/sec of `this`
* `'rate'` - the rate of acceleration in pixels/sec**2 of `this`
* `'posAngle'` - the angle in radians from the centered canvas origin
* `'motAngle'` - the angle of motion in radians relative to `this`
* `'accAngle'` - the angle of acceleration in radians relative to `this`

Please note that `_dis.image` and `_dis.context` are not listed as being get-able. Although they can be accessed directly with something like `mySprite._dis.context = somethingBad`, I would ask that this not be done without a *very* good reason. A normal user should never have to worry about these two objects as they are only used internally.

### Setting
The `Sprite` object has a single `set` method which accepts a string parameter telling the `Sprite` what it is you would like to `set`. The acceptable strings are as follows, anything else will throw an exception:
* Work in progress

# class TextBox
The `TextBox` class is a direct extension of the `Sprite` class. The only real difference between them is that a `Sprite` displays an image, whereas a `TextBox` displays text with an optional background and border.

## Attributes
### Overrides
* `_dis.context.textAlign` - how the text should be aligned
* `_dis.image.src` - will always be assigned to `""`

### New 
* `_text` - an `Array` of lines of text to be rendered
* `_background` - a collection of background variables
    * `color` - the background color
    * `alpha` - the background alpha
    * `visible` - boolean to determine if the background should be visible
* `_border` - a collection of border variables
    * `size` - size in pixels of the border
    * `color` - the border color
    * `alpha` - the border alpha
    * `visible` - boolean to determine if the border should be visible
* `_font` - a collection of font variables
    * `name` - the name of the font
    * `size` - the size of the font
    * `color` - the color of the font
    * `alpha` - the alpha of the font
* `_margins` - a collection of margin variables
    * `top` - the top margin size
    * `bottom` - the bottom margin size
    * `right` - the right margin size
    * `left` - the left margin size

## Methods
### Overrides
* `constructor(config)` - returns a reference to the newly created `TextBox`
* `get(what)` - returns `this.what`
* `set(what, to)` - `this.what = to` returns a reference to `this`
* `_draw()` - draw `this` on the canvas, called once per frame

### New
* `showBackground()` - makes background visible
* `hideBackground()` - makes background invisible
* `showBorder()` - makes border visible
* `hideBorder()` - makes border invisible
* `_fitText()` - resize `this` to perfectly frame the text

## Notes
Notes?! You don't need no freaking notes!

#class AniSprite
The `AniSprite` class behaves exactly like a normal `Sprite`, except that the `imageFile` provided to the constructor is a sprite sheet, and all of the cycles on that sprite sheet must be assigned a name, row, and number of frames.

## Attributes
There are no overrides of existing `Sprite` attributes. There are several extensions to the `_dis` object however.
### New
* `_dis` - determines how `this` should be displayed
    * `cycles` - an array of `AniCycle`s that describe the sprite sheet
    * `timer` - a custom `Timer` object used to determine when to switch frames
    * `current` - the current `AniCycle` being played
    * `sheetwidth` - the width of the sprite sheet
    * `sheetHeight` - the height of the sprite sheet
    * `cellWidth` - the width of each cell on the sprite sheet
    * `cellHeight` - the height of each cell on the sprite sheet
    * `frameRate` - speed of the animation, measured in frames/sec

## Methods
### Overrides
* `constructor(config)` - returns a reference to the newly created `AniSprite`
* `get(what)` - returns `this.what`
* `set(what, to)` - `this.what = to` returns a reference to `this`
* `_draw()` - draw `this` on the canvas, called once per frame
* `_update()` - make internal adjustments each frame, is run asynchronously

### New
* `play()` - plays the `_dis.current` animation cycle
* `pause()` - pauses the `_dis.current` animation cycle

## Notes
Last I checked they were *somewhere...over the rainbow*