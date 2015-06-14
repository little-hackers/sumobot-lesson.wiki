# SUMO BOT

https://github.com/makenai/sumobot-jr

Precut wood, ready to be assembled
sand the parts to be easier to put together (future versions may have the holes cut bigger so it may not need to be sanded)
assembled sumo bot and put arduino uno on
decorated the sumo bot with stickers
zip tied the motors inside of the sumo bot
the original sumo board jr was supposed to be connected the usb cable through java script
we switched to writing programs using the arduino ide, this let us use the sumo bot without being connected to the usb
this is the code to start controlling the bots
when you are not connected to the usb you are using the battery in the sumo bot

```
/*
 * Sumobot Jr for ATX Script Kids
 */
 
 #include <Servo.h>
 
 Servo left_motor;
 Servo right_motor;
 
 int bump_pin = 7;
 int ledPin = 13; // built in on the board
 
 void setup() {
   left_motor.attach(9);
   right_motor.attach(10);
   
   pinMode(bump_pin, INPUT_PULLUP);
   pinMode(ledPin,OUTPUT);   
 }
 
 void loop() {
   int bump = 0;
   
   // Turn light off
   digitalWrite(ledPin, 0);
       	 

   // Stop
   left_motor.writeMicroseconds(1500);
   right_motor.writeMicroseconds(1500);
   delay(1000);
   
   // Forward
   left_motor.writeMicroseconds(1000);
   right_motor.writeMicroseconds(2000);
   delay(1000);
   
   // Stop
   left_motor.writeMicroseconds(1500);
   right_motor.writeMicroseconds(1500);
   delay(1000);
   
   // Backward
   left_motor.writeMicroseconds(2000);
   right_motor.writeMicroseconds(1000);
   delay(1000);
   
   return;
 }

```



SUMO BOT BATTLES
we made a “ring” to see which sumo bot could push the others out 
we controlled the sumo bot using the usb and the java script console called johny-five


FUTURE STEPS
we wired up some buttons to make the sumo bot turn when it hit a wall
we were making the buttons so it could drive around by itself and turn by itself


