# Event Emitters
* All objects that emit events are members of EventEmitter class. These objects expose an eventEmitter.on() function that allows one or more functions to be attached to named events emitted by the object.
* const EventEmitter = require('events');
* const eventEmitter = new EventEmitter();
* eventEmitter.emit(name, cb) -> gives the signal for the listener
* eventEmitter.on(name, cb) -> responds to the signal
* keep cb single responsibility to minimize bugs (modularize everything).
