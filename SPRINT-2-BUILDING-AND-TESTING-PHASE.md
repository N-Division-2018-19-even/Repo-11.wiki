
## Sprint 2 building phase:

### Sub system name:

 **SENSING**

### Photo :

![IMG_20190507_231844](https://user-images.githubusercontent.com/46950948/57321575-4231de00-711f-11e9-8496-38040c38f7e5.jpg)




### Fabrication plan:
* For our project of shape sorting machine we used acrylic sheet to give support to the conveyor belt.
* So we used  laser cutting technique to cut the acrylic sheet according to the planned design.
* We need sensor stand to give support to the sensor and to block the cube.
* We used nylon rod for the rotation of conveyor belt.
* And we connected dc motor through the support of stand to the conveyor to rotate it. 


### Interaction Aspect Details:
* There is energy interaction between sensing to sorting,dispensing.
* There is no data interaction between sensing to sorting and dispensing.There is data interaction between sensing and sorting as they notify the object is sensed.
* As the material is moved from loading to sensing there is material interaction between it.
* Then it is passed through sensing to sorting they have material interaction.There is no direct material interaction between sensing to dispensing.
* Since the sensing unit is directly connected to loading and sorting unit there is spatial interaction between them. 
* There is no spatial interaction between sensing and dispensing.

### Program:
* #include <Servo.h>
* const int d1=2,d2=3,ir=3;
* void setup() {
* pinMode(d1,OUTPUT);
* pinMode(d2,OUTPUT);
* pinMode(ir,INPUT);
* Serial.begin(9600);
* }
* void loop() {
* movement();
* Serial.println(ir_state);

* }
* void movement()
* {
* digitalWrite(d1,HIGH);
* digitalWrite(d2,LOW);
* }

### Built subsystem photo:


## Sprint 2 testing phase:

### Functionally test report:
 * When we run the program of this phase by connecting the wires to arduino ,then by uploading, the dc motor worked and a the IR sensor worked and it is also senses the object.
* The conveyor was moving in clockwise direction. 