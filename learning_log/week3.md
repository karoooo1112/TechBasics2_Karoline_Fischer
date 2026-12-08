# Week 3  

## Introduction PWM Pin:  
= Pulse Width Modulation  
= digital pin that mimics analog output by switching rapidly between HIGH and LOW voltage 
- duty cycle --> the amount of time it stays HIGH
- recognizable by the little squiggly line (Pins 3, 5, 6, 9, 10, 11)
- Common uses: dimming LEDs (did that in class), DC motor/fan speed, Buzzers and audio, Servos
- paired with a 220 resistor

## Introduction Tilt Switch:  
= component that detects the tilting of an object 
- detects tilt through a little ball inside the Switch
- when not tilted, the ball lies on two nodes --> current can flow
- when tilted, the ball moves --> current can't flow (bc no connection between nodes)


## Introduction Serial.print():
= prints data to serial port as ASCII text 
- can be done in many different ways

```cpp
Serial.print(123);
Serial.print(1.234);
Serial.print('N');
Serial.print("Hello world");
```
Gives out:  
123  
1.23  
N  
Hello world  

- there are also additional parameters which can be specified

```cpp
Serial.print(78, BIN);
Serial.print(78, OCT);
Serial.print(78, DEC);
Serial.print(78, HEX);
Serial.print(1.2345, 0);
Serial.print(1.2345, 2);
Serial.print(1.2345, 4);
```
Gives out:  
1001110  
116  
78  
4E  
1  
1.23  
1.2345

Annnd to print with a new line:  
```cpp
Serial.println("Hello");
// so actually the output of the code lines above would all come out in the same line
// I'm not changing that though, wouldn't look good 
```

## Introduction digital.Read():
= reads the value from a specified digital pin  
--> either HIGH or LOW  

Syntax:  
```cpp
digitalRead(pin);
```
- pin = the pin number that should be read

## And what is digital.Write() again?
= write a HIGH or a LOW value to a digital pin 
- pin has to be configured as an INPUT or OUTPUT pin (sry for the reheat of former lessons, I've been slacking a little) with **pinMode()**
- Pin configured as OUTPUT Pin:
  - digital.Write will set voltage to 5V (HIGH) or 0V (LOW)
- Pin configured as INPUT Pin:
  - digital.Write will enable (HIGH) or disable (LOW) internal pull-up on input pin
  - recommended to set pinMode() to INPUT_PULLUP to enable internal pull-up resistor
 
- interesting:
  - if Pin is **not** set to OUTPUT and LED is connected to it --> then calling digitalWrite(pin, HIGH) --> LED may appear dim
  - without explicitly setting up pinMode() --> digitalWrite() acts like a large current-limiting resistor!!
  - (I think that happend somewhere, was wondering why the LED was so dim, don't know where though)


## Introduction AnalogRead():
= reads the value from a specified analog input pin 
- analog pin gives value between 0 and 1023
  - 0 = 0V
  - 1023 = maximum voltage (5V)
- voltage input range can also be changed with **analogReference()**
  - default is 10 bits
  - **analogReadResolution()** to change to a higher resolution
 

## New Components:
- **tilt switch**
- **potentiometer**
  - adjustable resistor (they're all just resistors! but in different ways...)
  - most commonly used for volume adjustment 
- **photoresistor** (LDR = Light Dependent Resistor)
  - lil guy with round head and wave line on it
  - light-sensitive resistor (it's a resistor!)
  - resistance decreases --> as intensity of light increases (so the brighter the light, the less resistance)
    - so interesting, how does it even do that??
    - what's going on inside this lil guy?
    


### And pictures from class:
<img width="1537" height="2048" alt="WhatsApp Image 2026-12-08 at 18 10 28" src="https://github.com/user-attachments/assets/03ca6cf2-a5fa-4b2a-86bb-8dbbb5b9d039" />  
<img width="2048" height="1537" alt="WhatsApp Image 2026-12-08 at 18 10 31" src="https://github.com/user-attachments/assets/bdbb8317-7d68-4718-b88f-d5913e7a3fad" />  
<img width="1537" height="2048" alt="WhatsApp Image 2026-12-08 at 18 10 28" src="https://github.com/user-attachments/assets/a767bdc3-e182-465b-b3ef-0320afcf5a7f" />  

























  
