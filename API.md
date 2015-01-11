EventEmitter
   	    |--Properties
			 |--_events {Object}
 	    |--Methods
 		      |--on(event, listener[, options])
		      |--once(event, listener[, options])
		      |--emit(event[, args...])
		      |--remove(event[, listener])
		      |--listeners([event])

Greenhorn {mixin EventEmitter}
	 |--Properties
		      |--isDown {Array}
		      |--currentState {String}
	 |--Methods
		   |--getMouseX()
		   |--getMouseY()
		   |--addButton([config])
		   |--changeState(stateName)
		   |--isRunning()
		   |--stop()
		   |--clear()
		   |--start([stateName])

Sprite {extends EventEmitter}
      |--Properties
		   |--_updateID {Number}
		   |--_pos {Object}
			  |--x {Number}
			  |--y {Number}
			  |--a {Number}
		   |--_mot {Object}
			  |--dx {Number}
			  |--dy {Number}
			  |--da {Number}
		   |--_acc {Object}
			  |--ddx {Number}
			  |--ddy {Number}
			  |--dda {Number}
		   |--_dis {Object}
			  |--width {Number}
			  |--height {Number}
			  |--level {Number}
			  |--visible {Boolean}
			  |--image {Image}
			  |--context {Canvas2dRenderingContext}
		   |--_bas {Object}
			  |--top {Function}
			  |--bottom {Function}
			  |--right {Function}
			  |--left {Function}
      |--Methods
		|--constructor([config])
		|--isRunning()
		|--_start()
		|--_stop()
		|--get(what[, _emit])
		|--set(what, to[, _emit])
		|--change(what, step[, _emit])
		|--collidesWith(other)
		|--distanceTo(other)
		|--angleTo(other)
		|--_draw()
		|--_update()
		|--report()
		|--log()
      |--Events
	       |--update
	       |--start
	       |--stop
	       |--draw
	       |--get:attr
	       |--set:attr
	       |--change:attr
   	       |--attr-cmp-value
	       |--off:boundary
	       |--hit:boundary
	       |--collisionWith:other
	       |--noCollisionWith:other
	       |--distanceTo:other-cmp-value
	       |--angleTo:other-cmp-value
	       |--isDown:key[(+|-)key...]
	       |--isUp:key[(+|-)key...]
	       |--mouse:hover
	       |--mouse:noHover
	       |--mouse:click
	       |--mouse:doubleClick
  	       |--mouse:move
	       |--mouse:down
	       |--mouse:up
	       |--mouse:rightClick

AniCycle
	|--Properties
		     |--frame
		     |--index
		     |--start
		     |--stop
		     |--name
	|--Methods
		  |--constructor(data)

AniSprite {extends Sprite}
	 |--Properties
		      |--_ani {Object}
		       	     |--cycles {Array}
			     |--timer {Timer}
			     |--current {AniCycle}
			     |--cellWidth {Number}
			     |--cellHeight {Number}
			     |--frameRate {Number}
			     |--orientation {String}
	 |--Methods
		   |--play()
		   |--pause()
		   |--stop()
	 |--Events
		  |--play
		  |--pause
		  |--stop

TextSprite {extends Sprite}
	  |--Properties
		       |--_text {Array}
		       |--_font {Object}
			       |--size {Number}
			       |--alpha {Number}
			       |--color {String}
			       |--align {String}
			       |--name {String}
		       |--_border {Object}
				 |--size {Number}
				 |--alpha {Number}
				 |--visible {Boolean}
				 |--color {String}
		       |--_outline {Object}
				  |--size {Number}
				  |--alpha {Number}
				  |--visible {Boolean}
				  |--color {String}
		       |--_margins {Object}
				  |--top {Number}
				  |--bottom {Number}
				  |--right {Number}
				  |--left {Number}
		       |--_background {Object}
				     |--alpha {Number}
				     |--visible {Boolean}
				     |--color {String}

Timer
     |--Properties
		  |--_elapsedTime {Number}
		  |--_startTime {Number}
     |--Methods
	       |--getStartTime()
	       |--getCurrentTime()
	       |--getElapsedTime()
	       |--start()
	       |--pause()
	       |--restart()
	       |--stop()

Sound
     |--Properties
		  |--_config {Object}
			    |--url {String}
			    |--loop {Boolean}
			    |--volume {Number}
			    |--autoplay {Boolean}
		  |--_audio {AudioElement}
		  |--_source {BufferSourceNode}
		  |--_buffer {AudioBuffer}
		  |--_isEnded {Boolean}
		  |--_startTime {Number}
		  |--_elapsedTime {Number}
     |--Methods
	       |--constructor([config])
	       |--play([opt])
	       |--restart([opt])
	       |--pause()
	       |--stop()