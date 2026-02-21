# Laboratory Report for Lab 3 of BAE305 Spring 2026
# Lab 4 – The Brain: Microcontrollers
By: Ada Lasley, Allison Lundy and Jasmyne Huynh

Submitted _______
# Introduction


# Methods/Tests

<p align="center">
  <img width="380" height="375" alt="image" src= "
https://github.com/user-attachments/assets/83c9edb6-226b-4019-a71e-87587ec9ca8e"
<br>
  <em>
  <br> Image 1. Top view of redboard after circuit was completed and soldered </em>
</p>
^EXAMPLE IMAGE

# Results

The initial downloaded code from the Arduino IDE app is as follows:

```c++
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);                       // wait for a second
}
```
This code has two sections: the setup function, which initializes the program and establishes the digital pin as an output, and the loop function, which will indefinitely turn on and off the LED in a perpetual loop.





**Table 1: Series Circuit Resistors**
|Resistor | Stated Value (ohms) | True Value (ohms) | Voltage Drop (V)|
|:-- | :--: | :--: | --:|
|R1 | 1000 | 980 | 1.199|
|R2 | 2200 | 2180 | 2.659|
|R3 | 5100 | 5034 | 6.138|

_Table 1. Displays the resistors' stated values, true measured values, and the measured voltage drop across them for Circuit 1._

^EXAMPLE TABLE

# Discussion


# Conclusion
