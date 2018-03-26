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

The `new-pos` socket function handler takes in one input value, the `newPosition`.
```javascript
socket.on('new-pos', function(newPosition) { 
  // ... code omitted ... //
});
```

However, the Sketch drawing context has several drawing attributes that can be specified. Some of these include line cap, stroke color, line width, and position.
```javascript
ctx.lineCap = 'round';
ctx.lineJoin = 'round';
ctx.fillStyle = ctx.strokeStyle = COLOUR;
ctx.lineWidth = radius;
ctx.beginPath();  //begin a adrawing
ctx.moveTo( previousPosition[0], previousPosition[1] ); // from
ctx.lineTo( newPosition[0],  newPosition[1]); // to
ctx.stroke(); // and only draw a stroke
previousPosition=newPosition; // update to the new position.
```

### A.3 How can the screen be cleared?
Clearing happens in a similar way as drawing. In the **server.js** file, the parser function handler reads the serial port for data from the sensors. If it reads a `rst` signal from the sensors, it performs an `io.emit` which relays the information the **client.js**
```javascript
parser.on('data', function(data) {
  // ... code omitted ... //
  if(data=='rst'){  // if its the 'rst' string call reset
    io.emit('reset');
  }
  // ... code omitted ... //
});
```
In **client.js**, the `io.emit` for `'reset'` triggers the `socket.on` function handler for `'reset'`. This calls the `ctx.clear()` function which clears the canvas in the browser.
```javascript
socket.on('reset', function() { // on a 'reset' message clean and reste firstMessage
      firstMessage=true;
      ctx.clear();
});
```

### [Continue to Part B](https://github.com/shetharp/etch-a-sketch/wiki/Part-B)
