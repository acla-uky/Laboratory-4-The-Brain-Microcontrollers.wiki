# Laboratory Report for Lab 3 of BAE305 Spring 2026
# Lab 4 – The Brain: Microcontrollers
By: Ada Lasley, Allison Lundy and Jasmyne Huynh

Submitted 2/23/26
# Introduction
The objective of this lab was to familiarize ourselves with the Arduino IDE and Red Board through various coding prompts to manipulate circuit elements. In this lab, we used Arduino IDE code to make an LED blink at different rates, controlled the blinking rates with a potentiometer, used a photoresistor and voltage threshold to make it act as a nightlight, and dimmed the LED using PWM mapping. We also analyzed Pulse Width Modulation (PMW) with digital and analog signal readings on an oscilloscope (o-scope). 

# Methods/Tests
The first circuit of this lab, which can be seen in Image 1, was made based on the description provided in the lab manual. A reference circuit can be seen in Image 2. The series LED and resistor were connected to pin 13 in the RedBoard, allowing the LED to be manipulated with the Arduino IDE code below.

<p align="center">
  <img width="380" height="400" alt="image" src= "
https://github.com/user-attachments/assets/bc655118-a729-43c8-881e-c09cfd3979ea"
<br>
  <em>
  <br> Image 1. Initial circuit used to relay Arduino IDE code </em>
</p>

<p align="center">
<img width="725" height="519" alt="Lab Notebook BAE 305" src="https://github.com/user-attachments/assets/cb2aa476-5a2d-4d71-9da6-c5d1a18a915d" />
<br>
  <em>
  <br> Image 2. Circuit diagram used for reference of initial circuit </em>
</p>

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
<p align="center"> <em> Code Set 1. The code used to control the LED's frequency of blinking</em>

The loop section in this code commanded the LED to blink at a rate based on the designated `delay()` sections in the code. These delay durations could be manually changed by the operator depending on how many milliseconds were wanted between each blink. Using this, we were able to lower the delay between the LED turning on vs the LED turning off to a number to where the LED appeared to the human eye to be emitting a constant light. The code used can be seen below with a default delay time of 1000 milliseconds. This knowledge was used in the next circuit and section of code. 

Next, a potentiometer was connected as can be seen in Image 3 based on the reference circuit we used in Image 4. The potentiometer circuit was constructed on the same redboard as the first circuit with its variable resistance pin connected to A0, and allowed for the potentiometer to be used to manipulate the LED circuit using Code 2 shown below. It was confirmed that the Baud Rate on the serial monitor was 9600 bps, and the default AnalogueReadSerial code (Code Set 2) was altered to include the LED signals so that the delay time would be the value of the variable on the value set by the potentiometer (Code Set 3). This can be seen in the code snippet below. 

<p align="center">
  <img width="380" height="415" alt="image" src= "https://github.com/user-attachments/assets/7c09094e-211b-4dda-9865-d93ce978138d"
<br>
  <em>
  <br> Image 3. The circuit used with a potentiometer </em>
</p>

<p align="center">
  <img width="616" height="529" alt="circuit 2 w potent" src="https://github.com/user-attachments/assets/630a3f16-bc69-43b4-a33b-bb62a1f50e88" />"
<br>
  <em>
  <br> Image 4. The circuit diagram used for reference when adding a potentiometer </em>
</p>

```c++
// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);        // delay in between reads for stability
}
```
<p align="center"> <em> Code Set 2. The default AnalogueReadSerial code as provided by the Arduino IDE program.  </em></p>

```c++ 
// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);

  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(sensorValue);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(sensorValue);                       // wait for a second
  
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);        // delay in between reads for stability

}

 ```
<p align="center"> <em> Code Set 3. Code Set 2 with the LED write and delay commands added in with sensorValue as the delay duration.  </em></p>

Using this setup, we were able to alter the blinking rate of the LED using the potentiometer.

Next, we replaced the potentiometer dial with a photoresistor in series with a resistor. This circuit and its reference diagram can both be seen below. This circuit was constructed on the same redboard as the first circuit and is shown below in Image 5.

<p align="center">
  <img width="380" height="420" alt="image" src= "https://github.com/user-attachments/assets/7d8f3d6e-ccb7-43f1-9c3e-6ad9d96eed54"
<br>
  <em>
  <br> Image 5. Physical circuit including a photoresistor </em>
</p>

<p align="center">
  <img width="472" height="478" alt="circuit w photo" src="https://github.com/user-attachments/assets/170869da-3ee4-4322-bd53-c9e54472f79b" />"
<br>
  <em>
  <br> Image 6. Circuit diagram used for reference of circuit including photoresistor </em>
</p>


The serial monitor window displaying values was observed with different objects covering the photo resistor. A few examples are seen below, but other objects included an opaque piece of paper and a sweatshirt sleeve. 


<p align="center">
  <img width="597" height="524" alt="image" src= "https://github.com/user-attachments/assets/467bc48e-4b6b-49c6-a86d-195cb0bd3c3e"
<br>
  <em>
  <br> Image 7. Photoresistor being covered with a translucent bag </em>
</p>

<p align="center">
  <img width="597" height="535" alt="image" src= "https://github.com/user-attachments/assets/63f62e6f-4a3c-43da-b982-f61d8636a0d8"
<br>
  <em>
  <br> Image 8. Photoresistor with full brightness flash light directly on </em>
</p>

After finding a range of output values from the photoresistor with different objects, a mid-range value was determined. This value essentially was the darkness threshhold for the circuit and was used as the determining factor in night and day or light and dark. Using this mid range value, an "if-else statement" was added to the code on Arduino IDE to make the circuit act as a true night light. This change in code can be seen below. 

```c++
// the setup routine runs once when you press reset: 
void setup() { 
  // initialize serial communication at 9600 bits per second: 
  Serial.begin(9600); 
  // initialize digital pin LED_BUILTIN as an output. 
  pinMode(LED_BUILTIN, OUTPUT); 
} 
// the loop routine runs over and over again forever: 
void loop() { 
  // read the input on analog pin 0: 
  int sensorValue = analogRead(A0); 
if(sensorValue < 600){ 
//run if true 
digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level) 
  delay(10);                       // wait for a second 
} 
else{ 
//run if false 
digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW 
  delay(11);                       // wait for a second 
} 
  // print out the value you read: 
  Serial.println(sensorValue); 
  delay(1);        // delay in between reads for stability 
 ```
<p align = "center"> <em> Code Set 4. The code used to make the photoresistor detected values control the LED as a night light</em> </p>

Using this, we were able to cause the LED to come on only when covered or in the dark.

Lastly, we used PWM to create an LED dimmer. This was done by returning to the circuit from part two and changing the LED pin to one what was PWM capable. Using the `map()` function, we mapped the potentiometer range of 0 - 1023 to a range of 0 - 225. Using the mapped value, a scaled version of the potentiometer command was written to the LED, causing the light to dim as the knob was turned. This code is shown below in Code Set 5. 

```c++
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
  
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  
  int mappedValue = map(sensorValue, 0, 1023, 0, 255);
  analogWrite(11, mappedValue);

  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);        // delay in between reads for stability
}
```
<p align = "center"> <em> Code Set 5. The code used to allow the potentiometer to dim the LED.</em> </p>

After completing this, we observed what a PMW signal looked like on an o-scope. At first, we saw the entire reading on the o-scope move up and down as we moved the potentiometer--this was because it was originally set to the AC setting, and because AC coupling sets 0 at the mean, turning the dial on the potentiometer changed what the output displayed as 0. After switching the o-scope to read DC, we were able to observe how turning the potentiometer effected the on and off signal. Examples of the different near-extremes can be seen below. 

<p align="center">
  <img width="597" height="540" alt="image" src= "https://github.com/user-attachments/assets/d54f4c15-f45f-479d-8d2d-4ef5c3b6b75f"
<br>
  <em>
  <br> Image 9. O-scope with digital signal on percentage high </em>
</p>



<p align="center">
  <img width="597" height="540" alt="image" src= "https://github.com/user-attachments/assets/f4d1b50c-8999-432a-acb5-447be53c4830"
<br>
  <em>
  <br> Image 10. O-scope with digital signal on percentage low </em>
</p>

# Results

The initial downloaded "Blink" code from the Arduino IDE app is as follows:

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
This code has two sections: the setup function, which initializes the program and establishes the digital pin as an output, and the loop function, which will indefinitely turn on and off the LED in a perpetual loop. Changing the number in either of the `delay()` commands will change the amount of time that the LED spends on and off, hereby changing the speed that the loop repeats and the flickering rate of the LED.

We found that at a delay time of 11 milliseconds, the light appeared to stay consistently lit. The only changes that we made to the code to accomplish this were changing the `delay()` values to 11, as is shown in the edited loop section below.

```c++
// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(11);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(11);                       // wait for a second
```

The next section of the lab involved editing the "AnalogueReadSerial" code, which, like the "Blink" code, is a default example program provided by the Arduino IDE app. The unaltered code is as follows:

```c++
// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);        // delay in between reads for stability
}
```
Like the first code, this one also contains a setup function, which initializes the communication, and the loop section, which repeatedly reads an input value from the analog pin and prints the value to a scrolling list. 

In order to make the potentiometer on the second circuit control the LED, we made the following alterations to the code:

```c++
// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);

  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(sensorValue);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(sensorValue);                       // wait for a second
  
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);        // delay in between reads for stability
```
With the addition of the two `digitalWrite()` and `delay()` commands into the loop section from the Blink program, we were able to map the input value of the pin to a duration for which the LED would blink, allowing us to change the frequency of the LED's flashing using the potentiometer. 

Next, we replaced the potentiometer with a photoresistor in series with a 10 kΩ resistor, and, using different objects, recorded the analog output values for different lighting scenarios.

**Table 1: Photoresistor Output Values from Different Light Sources**
|Covering Method | Analog Values |
|:-- | --: |
| Flashlight | 1010 |
| Uncovered | 947 |
| Clear Plastic Bag | 914 |
| Finger | 583 |
| Paper on top, finger on bottom | 94 |
| Completely with sleeve and fist over it | 0 |

_Table 1. Shows the digital output values from different photoresistor input scenarios._

Using these values, we decided that 600 would serve as an adequate 'darkness threshhold' for our nightlight, and made the following edits to the code:

```c++
// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  
if(sensorValue < 600){
//run if true
digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(10);                       // wait for a second
}
else{
//run if false
digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(11);                       // wait for a second

}
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);        // delay in between reads for stability

```
In the initiation section of the code, we added the `pinMode()` command to initialize digital pin LED_BUILTIN as an output, and in the loop, we added an if/else statement that would turn on the LED for a brightness level over 600 and turn off the LED for a brightness level under 600.

Next, after replacing the photoresistor with the potentiometer from part 2 and changing the LED pin to a PWM-capable one, we altered the code to use the potentiometer as an LED dimmer:

```c++
// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
  
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  
  int mappedValue = map(sensorValue, 0, 1023, 0, 255);
  analogWrite(11, mappedValue);

  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);        // delay in between reads for stability
}

```
In the loop, we used the `map()` function so that the read voltage from the potentiometer would be mapped to a value from 0 to 255, and then wrote the new mapped value to the LED pin using the `analogWrite` function. With this, we were able to use the potentiometer to dim the LED.

# Discussion

During part 1 of this lab, we learned how to send a program to the Arduino through Arduino IDE. The program "Blink" turns the LED on, waits a set amount of time, turns off, and repeats. The program had a setup function to initialize the LED pin, and a loop function to repeatedly switch the LED on and off. We also learned that the minimum delay is 11 ms for the LED to appear continuously on due to persistence of vision. The group found that this could play roles in examples like smoothness of monitors and TVs , FPS, and cinematography.

During part 2, we explored analog signals. Analog depicts a smooth sinusoidal curve with an infinite number of incremental values. Digital only has two options, on or off. Digital is a square wave, has steps, or has intervals that can be counted with fingers. Analog can represent quantities such as colors, time, temperature, or length. Digital is seen in Digital clocks or a multimeter. During the lab the Serial Monitor Refresh rate would change as the potentiometer was moved to control the LED blinking time. As the potentiometer was adjusted, the blinking rate increased and the time delay decreased, which caused a faster refresh rate. Likewise, when the blinking rate was slower and the time delay increased, which caused a slower refresh rate.

During part 3, a photoresistor had been incorporated into the circuit. When using different objects to cover the photoresistor it was seen the minimum value we could reach was 0 when covering entirely around it with a sweatshirt sleeve. The maximum value the group could reach was 1010 when shining a phone flashlight directly onto the photoresistor. It was also noticed the LED would turn on or off immediately, to the naked eye, when removing a light-blocking object. It takes a minimal amount of time, but it appears immediate because the refresh rate was so high that it is perceived to be immediate by the human eye. So even though the proportion of on or off is being changed, it appears as the voltage is gradually changing because of the switching happening so quickly.

During part 4, the oscilloscope was connected and the potentiometer was used to increase or decrease brightness of the LED via a PWM signal. With the oscilloscope, it was seen the brighter the light is, the width, or time on, of the wave displayed increased. Vice versa, with the dimmer the light corresponding to a the decrease in the time on. 

# Conclusion

The most important things that we learned from this lab were the various ways that code and a microcontroller could be used to manipulate circuit elements. We learned how to grab default Arduino IDE code and combine different pieces of it (as we did with adding the Blink code into the AnalogueReadSerial code). We also learned how to incorporate a potentiometer and photoresistor into the circuit and how to process their inputs using code. We also learned how to use PWM on an Arduino in order to simulate an analog output as a digital one.
