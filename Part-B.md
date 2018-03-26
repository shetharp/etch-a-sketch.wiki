# Part B. Etch a Sketch

### B.1 Describe which sensors you are using as inputs and why.
I am using 2 potentiometers to track the X and Y coordinates. Using two potentiometers allows us to modify the X and Y coordinates simultaneously. Plus, in terms of user experience, they are very reminiscent of the "knobs" on traditional Etch-a-Sketches. 😊

I also use a button to trigger a reset signal because it is a quick and uncomplicated way to clear the canvas.


### B.2 In what format does the server expect the X & Y values from the Arduino?
The data that we relay from the serial to the server needs to be a comma separated string of the X and Y values. For example: `"0,1023"`. The server code in **server.js** shows us how it parses the data with the following line:
```javascript
parser.on('data', function(data) { // on data from the arduino
  // ... omitted code ... //
  var transmitData = [data.split(',')[0],data.split(',')[1]];
  // ... omitted code ... //
});
```

I wrote my code in **sensorCode.ino** accordingly to match the parsing pattern.
```c
String data = String(PositionX) + "," + String(PositionY) + "\r\n";
Serial.print(data.c_str());
```


### B.3 What else does the Arduino need to do? The sensorCode folder has an almost working example.
I got the Arduino working by plugging it into my computer and uploading my modified **sensorCode.ino** to the Arduiono. Then, I plugged my Arduino into my Raspberry Pi to have it work with the node server.

To get the **sensorCode.ino** file to work, I followed most of the hints in the TODOs.
1. I had to set the Serial port to `115200` in the setup function.   
2. I updated and added constants/variables for the pins associated with my sensors.
   * Set X Potentiometer to PIN `A4`
   * Set Y Potentiometer to PIN `A3`
   * Set Reset Button to PIN `2`.
3. Implement functionality to read analog values for X and Y Potentiometers.
4. Format X and Y coordinate values as a comma separated string.
5. Read Button state and determine if a reset was triggered
6. Write to the appropriate signal data to Serial port


### B.4 What range of output X & Y values do you need? Is it better to map the values from the inputs to the outputs in the Arduino code, the Node code or Client code? Why?
    
The potentiometer values range from `0 - 1023` which is a 10-bit value. It is a bad idea to map these values upfront in the Arduino code because this lowers the "resolution" of the signal. Since the sensor values and Arduino code are the lowest layer in this pipeline, any loss in resolution here cannot be recovered in later stages (Server-side or Client-side code).

If our goal is to map these sensor values to the height and width of the user's screen, it is best to do the mapping on the Client side. This makes sense because Clients may have screens of varying sizes, but the sensor value range is always known. The Client code can always adapt the sensor values without loss of fidelity to match the screen dimensions.


### B.5 How often do you need to be sending data from the Arduino?
The provided code was sending sensor values from the Arduino to the server every 2.5 seconds. I updated it to 100 milliseconds because that resulted in a much smoother user experience on the client side. This makes sense because our goal is to provide the user as immediate feedback as possible on their actions.


### B.6 Include a copy of the Arduino code, and a copy of your Server and client side code.
The below code excerpts only implement my Reset Button and X and Y Potentiometers. This code **does not** include my additional features.

**sensorCode.ino**
```cpp
#define SENSORPINX A4 // x axis
#define SENSORPINY A3 // y axis
#define BUTTONPIN 2 // reset button

 //TODO: define other sensor inputs

unsigned long targetTime=0;
const unsigned long interval=100; //TODO: How fast should we read
const String reset = "rst";
unsigned long startPress = 0;

void setup(){
// TODO: begin the serial connection with a baudrate of 115200
  Serial.begin(115200);
  pinMode(BUTTONPIN, INPUT);
}


void loop(){
	if(millis()>=targetTime){
		targetTime= millis()+interval;

		 //TODO: Add other sensor read outs
     //TODO: convert values into a string https://www.arduino.cc/en/Tutorial/StringConstructors
		 //TODO: combine them into a string that can be understood by server.js
		 //TODO: send the string over serial
     int PositionX = analogRead(SENSORPINX);
     int PositionY = analogRead(SENSORPINY);
     String data = String(PositionX) + "," + String(PositionY) + "\r\n";
     Serial.print(data.c_str());
	}

  // Require a 1.5 second long press on the button to trigger a reset
  int buttonState = digitalRead(BUTTONPIN);
  if (buttonState == HIGH && !startPress) {
    // TODO: Detect if you want to reset the screen(shake the etch-a-sketch)
    // TODO: write the reset message(see server.js) to the serial port
    startPress = millis();
  }
  if (buttonState == LOW && startPress) {
    if ((millis() - startPress) >= 1500) {
      Serial.println(reset.c_str());
    }
    startPress = 0;
  }
}
```
