# Namespaces:
* Equivalent to endpoint/path/channel
* Great for custom "routes"
* example:
`const nsp = io.of('/my-namespace');`
`nsp.on('connection', function(socket){`
`console.log('someone connected');`
`});`
`nsp.emit('hi', 'everyone!');`

# Rooms:
* Within each namespace you can have rooms
* Use `join` to 
* Example:
`io.on('connection', function(socket){`
  `socket.join('some room');`
`});`