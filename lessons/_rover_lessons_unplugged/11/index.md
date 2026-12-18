---
layout: lesson
title: Lesson 11 &middot; Adding A Brain (Arduino Controller) To Our Rover
suggested_time: 50-60 min
videos:
    - link: 
      text:  Adding A Brain (Arduino Controller) To Our Rover
---

### What You'll Need

Before we start, make sure that you have everything that you need for this lesson.

- 1 x 400-pin breadboard
- Assembled Rover Car
- 5 x 7.5V Battery Holder
- 5 x AA Batteries
- Arduino Uno

### Overview

In this lesson we will add a brain to our Rover in the form of an Arduino controller, which will be able to let our Rover act and think on its own.  Your Arduino controller Topics covered include:

- The role of a computer in a robot
- What is physical computing
- Wiring a button to the Arduino
- Wiring the 4-position dipswitch to the Arduino
- Learning about the potentiometer and wiring it to the Arduino
- Wiring an LED + resistor and triggering it to turn  base on the potentiometer
- Examining the code between the button, dipswitch, LED and potentiometer


### Full Tutorial Video

Coming soon..

### Pre-loaded Code On Your Uno

The Arduino Uno is already pre-loaded with code.  Here it is just for your reference.

```c++
//******** Macro Definitions **************//
#define FULL_SPEED 255
#define SLOWER_SPEED 230

//******** Pin Assignments **************//

//- button pin
int button_pin = 2;

//- led pin
int led_pin = 7;

//- right motor
int motb_pin1 = 3; //b-2a
int motb_pin2 = 11;//b-1a

//-left motor
int mota_pin1 = 9; //a-1b
int mota_pin2 = 10;//a-1a

//- ultrasonic 
int trig_pin = 4;
int echo_pin = 5;


//******** Global Variables **************//
int time_delay = 0;
bool debug_mode = false;
int operation = 0;

//******** Setup Function **************//
void setup() {

  //-Control Motor B
  pinMode(motb_pin1,OUTPUT);
  pinMode(motb_pin2,OUTPUT);

  //-Control Motor A
  pinMode(mota_pin1,OUTPUT);
  pinMode(mota_pin2,OUTPUT);

  //- button
  pinMode(button_pin,INPUT_PULLUP);

  //-ultrasonic pin
  pinMode(trig_pin,OUTPUT);
  pinMode(echo_pin,INPUT);
  
  //-led
  pinMode(led_pin,OUTPUT);
  
  //-dipswitch
  pinMode(A1,INPUT_PULLUP);
  pinMode(A2,INPUT_PULLUP);
  pinMode(A3,INPUT_PULLUP);
  pinMode(A4,INPUT_PULLUP);
  
  //-potentiometer
  pinMode(A0,INPUT);
  
  time_delay = 0;
  debug_mode = false;
  operation = 0;

  Serial.begin(9600);

}

//******** Binary Decoding Of Dipswitch **************//

int decodeDipSwitch() {
    
    //- most significant bit will be marked with 1 on the dipswitch
    //- least significant bit will be marked with 4 on the dipswitch
    int b3 = digitalRead(A1);
    int b2 = digitalRead(A2);
    int b1 = digitalRead(A3);
    int b0 = digitalRead(A4);
    
    int finalValue = 0;
    
    finalValue = b3;
    finalValue = (finalValue << 1) | b2;
    finalValue = (finalValue << 1) | b1;
    finalValue = (finalValue << 1) | b0;
    
    //- invert value so that 1 is the same as "ON" on the dipswitch
    return finalValue ^ 0b1111;
    
}

//******** Translate potentiometer value to speed **************//

int getPotValTime() {
    int analogVal = analogRead(A0);
    
    //- map 10-bit analog value to 0-10000.  Used for delay
    analogVal = map(analogVal,0,1023,0,10000);
    
    return analogVal;
}

int getPotValUltrasonic() {
    int analogVal = analogRead(A0);
    
    //- map 10-bit analog value to 0-10000.  Used for ultrasonic
    analogVal = map(analogVal,0,1023,0,100);
    
    return analogVal;
}



//******** Car Navigation Functions **************//

void moveForward(int speeda, int speedb) {

  //- motor a
  analogWrite(mota_pin1,speeda);
  analogWrite(mota_pin2,0);

  //- motor b
  analogWrite(motb_pin1,0);
  analogWrite(motb_pin2,speedb);

}

void moveBackward(int speeda, int speedb) {

  //- motor a
  analogWrite(mota_pin1,0);
  analogWrite(mota_pin2,speeda);

  //- motor b
  analogWrite(motb_pin1,speedb);
  analogWrite(motb_pin2,0);
}


void tankRight() {

  //- motor b is backward
  analogWrite(motb_pin1,FULL_SPEED);
  analogWrite(motb_pin2,0);

  //- motor a moves forward
  analogWrite(mota_pin1,FULL_SPEED);
  analogWrite(mota_pin2,0);
}

void tankLeft() {

  //- motor a is backward
  analogWrite(mota_pin1,0);
  analogWrite(mota_pin2,FULL_SPEED);

  //- motor b moves forward
  analogWrite(motb_pin1,0);
  analogWrite(motb_pin2,FULL_SPEED);

}

void istop() {
  //- motor a
  analogWrite(mota_pin1,FULL_SPEED);
  analogWrite(mota_pin2,FULL_SPEED);

  //- motor b
  analogWrite(motb_pin1,FULL_SPEED);
  analogWrite(motb_pin2,FULL_SPEED);
}

void rstop() {
  //- motor a
  analogWrite(mota_pin1,0);
  analogWrite(mota_pin2,0);

  //- motor b
  analogWrite(motb_pin1,0);
  analogWrite(motb_pin2,0);
}

//******** Ultrasonic Sensing **************//


//-sends sound out and receives sound
//-returns the distance in centimeters
int ultrasonic() {

  long time;
  float distance;

  //-trigger a sound 
  // send out trigger signal
  digitalWrite(trig_pin, LOW);
  delayMicroseconds(2);
  digitalWrite(trig_pin, HIGH);
  delayMicroseconds(20);
  digitalWrite(trig_pin, LOW);

  //- a sound has gone out!!
  //- wait for a sound to come back

  time = pulseIn(echo_pin, HIGH);

  //- calculate the distance in centimeters
  distance = 0.01715 * time;

  return distance;

}

void moveToWall(int speeda, int speedb, int target_distance) {

  int distance = ultrasonic();
  Serial.println(distance);
  
  ledOff();
  
  moveForward(speeda,speedb);
  //-stop when you hit a wall!!
  delay(300);

  while (distance > target_distance) {
    //-do nothing except check distance
    distance = ultrasonic();
    Serial.println(distance);
  }
  //-stop!!!
  istop();
  
  ledOn();

}

void lookForObject() {

  ledOff();
  int distance = ultrasonic();

  while (distance > 10) {
    //-do nothing except check distance
    distance = ultrasonic();
  }
  ledOn();

}

void ledOn() {
    digitalWrite(led_pin,HIGH);
}

void ledOff() {
    digitalWrite(led_pin,LOW);
}

void ledBlink() {
    ledOn();
    delay(getPotValTime());
    ledOff();
}

void loop() {

    if (debug_mode == true) {
        Serial.print("DIPSWITCH VALUE: ");
        Serial.println(decodeDipSwitch());
        Serial.print("POTENTIOMETER TIME VALUE: ");
        Serial.println(getPotValTime());
        Serial.print("ULTRASONIC VALUE: ");
        Serial.print(ultrasonic());
        Serial.println(" cm");
        Serial.print("POTENTIOMETER TARGET DISTANCE VALUE: ");
        Serial.println(getPotValUltrasonic());
        delay(500);
        
    }
    
    //- delay for serial monitor so commmunication is not overwhelmed
    delay(100);
      
    //- select operation once button is pressed
      
    if (digitalRead(button_pin) == LOW) {
         operation = decodeDipSwitch();
         
         Serial.print("Operation Triggered! ");
         Serial.println(decodeDipSwitch());
         
        //- turn off debug mode each time you trigger an operation.
        //- if you want it on, select value 15 on the dipswitch
        //- it will show debug values until you press the button again.
        debug_mode = false;
        
        //- also turn LED off
        ledOff();
         
         switch (operation) {
            
            case 0: // 0000
                Serial.println("LED off!");
                ledOff();
                break;
            case 1: // 0001
                Serial.println("LED on!");
                ledOn();
                break; 
            case 2: // 0010
                Serial.println("LED blink!");
                ledBlink();
                break;
            case 3: // 0011
                Serial.println("Moving forward at full speed!");
                moveForward(FULL_SPEED, FULL_SPEED);
                delay(getPotValTime());
                rstop();
                break;
            case 4: // 0100
                Serial.println("Moving backward at full speed!");
                moveBackward(FULL_SPEED, FULL_SPEED);
                delay(getPotValTime());
                rstop();
                break;
            case 5: // 0101
                Serial.println("Moving forward at slower speed!");
                moveForward(SLOWER_SPEED, SLOWER_SPEED);
                delay(getPotValTime());
                rstop();
                break;
            case 6: // 0110
                Serial.println("Moving backward at slower speed!");
                moveBackward(SLOWER_SPEED, SLOWER_SPEED);
                delay(getPotValTime());
                rstop();
                break;
            case 7: // 0111
                Serial.println("Tank Left!");
                tankLeft();
                delay(getPotValTime());
                rstop();
                break;
            case 8: // 1000
                Serial.println("Tank Right!");
                tankRight();
                delay(getPotValTime());
                rstop();
                break;
            case 9: // 1001
                Serial.println("Looking for object! 10 cm away.  Will turn on LED when I see something!");
                lookForObject();
                break;
            case 10: // 1010
                Serial.println("Move to object 5 cm away. Full speed.");
                moveToWall(FULL_SPEED,FULL_SPEED,5);
                break;
            case 11: // 1011
                Serial.println("Move to object 10 cm away. Full speed.");
                moveToWall(FULL_SPEED,FULL_SPEED,10);
                break;
            case 12: // 1100
                Serial.println("Move to object 5 cm away. Slower speed.");
                moveToWall(SLOWER_SPEED,SLOWER_SPEED,5);
                break;
            case 13: // 1101
                Serial.println("Move to object.  Distance away determined by potentiometer. Fast Speed");
                moveToWall(FULL_SPEED,FULL_SPEED,getPotValUltrasonic());
                break;
            case 14: // 1110
                Serial.println("Move to object.  Distance away determined by potentiometer. Slower Speed");
                moveToWall(SLOWER_SPEED,SLOWER_SPEED,getPotValUltrasonic());
                break;
            case 15: // 1111
                Serial.println("Entering debug mode");
                debug_mode = true;
                break;
            default:
                Serial.println("Unknown Command");
                break;
        }
        
    }
    
}
```

