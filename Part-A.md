# Part A. Node Canvas


### First Time Set Up
1. Connect to raspberry pi `ssh pi@ixe47` in local terminal
2. Clone this repo to the raspberry pi `git clone https://github.com/shetharp/etch-a-sketch.git`
3. Change working directory to etch a sketch `cd etch-a-sketch`
4. One time install all dependencies `npm install`
5. Run the node server `node server.js`
6. View the canvas webpage in local browser by navigating to `http://ixe47:8000`


### A.1 Where in this code does the drawing occur?
The drawing code is in **client.js** and occurs when the `socket.on('new-pos', function(newPosition) { ... });` function handler is called.

### A.2 What are the inputs to the drawing function?

### A.3 How can the screen be cleared?

