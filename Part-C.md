# Part C. Make it yours
![Pi and Arduino](https://raw.githubusercontent.com/shetharp/etch-a-sketch/master/pi%20and%20arduino%20-%20etch-a-sketch.jpeg)

For my Etch-a-Sketch, I worked alone and added two features.
1. **Long-press button to clear screen**
    * Rather than simply pressing a button to reset, I decided to check if the button was pressed for longer than `1.5 seconds`
    * I did this because the physical Arduino interface is small and wanted to mitigate the risk of accidentally erasing your work
2. **Force Sensitive Resistor to modify stroke width**
    * I used a FSR to allow users to modify the line width radius from the default 3 pixels
    * The FSR provides values in the range of `0 - 1023`, so I pass the sensor value to **client.js** via a `io.emit` on a `lnw` function handler. The signal data is formatted as a comma separated string such as `lnw,1023`.
    * The signal is passed to **client.js** only if the FSR value registers above `100` to reduce possible erros
    * In **client.js**, I divide the sensor value by `50` and `floor()` it in order to get line weight ranges of `2px - 20px`
    * Using an FSR in this fashion made sense because from a user-interaction perspective, "squeezing" or "pinching" harder can be associated with a thicker, bolder line.


### C.1 Upload video of your Etch-a-Sketch in action, being used by someone else in the class!
### [View Some Sketching!!!](https://drive.google.com/open?id=1g5QW2VUSx5g3MM2h0to2qLFdD8hrhBPI)

![Arduino Interface](https://github.com/shetharp/etch-a-sketch/blob/master/ardunio%20interface%20-%20etch-a-sketch.jpeg)
![Etch-a-Sketch](https://raw.githubusercontent.com/shetharp/etch-a-sketch/master/etch-a-sketch.jpeg)

### [View Some Sketching!!!](https://drive.google.com/open?id=1g5QW2VUSx5g3MM2h0to2qLFdD8hrhBPI)
#### View [sensorCode.ino](https://github.com/shetharp/etch-a-sketch/blob/master/sensorCode/sensorCode.ino)
#### View [server.js](https://github.com/shetharp/etch-a-sketch/blob/master/server.js)
#### View [client.js](https://github.com/shetharp/etch-a-sketch/blob/master/public/client.js) 