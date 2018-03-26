# Part A. Node Canvas


### First Time Set Up
1. Connect to raspberry pi `ssh pi@ixe47` in local terminal
2. Clone this repo to the raspberry pi `git clone https://github.com/shetharp/etch-a-sketch.git`
3. Change working directory to etch a sketch `cd etch-a-sketch`
4. One time install all dependencies `npm install`
5. Run the node server `node server.js`
6. View the canvas webpage in local browser by navigating to `http://ixe47:8000`


### A.1 Where in this code does the drawing occur?
In the **server.js** file, the parser function handler reads the serial port for data from the sensors.
```javascript
parser.on('data', function(data) {
  // ... code omitted ... //
  io.emit('new-pos', transmitData);
  // ... code omitted ... //
});
```
If it receives new data from the sensors (that is not the reset signal), it passes the data over to the **client.js** file via an `io.emit('new-pos', transmitData);` call.

The `io.emit` for `'new-pos'` triggers the `socket.on` handler for `new-pos` in **client.js**, which is responsible for drawing to the client. This handler checks to see if the data received is in a new position from the previous position, and if so, draws a line segment to the canvas.
```javascript
socket.on('new-pos', function(newPosition) { 
  // ... code omitted ... //
});
``` 



### A.2 What are the inputs to the drawing function?

### A.3 How can the screen be cleared?

