
## Sprint 1 building phase:


### Sub system name:
                    Loading

### Fabrication plan:
* We used sheet metal to build this phase.
* We went to workshop to bend the sheet metal to our required shape and we cut the unused part and soldered it accordingly.
* We used aluminium square pipe to give support to the storage and we used  -------------     to cut the required part and required shape.
* we attached storage unit to the base through nut and bolt.
* And we connected storage  to stand by using nut and bolt.

### Interaction Aspect Details:
* There is electrical energy interaction between sub systems like sensing,sorting and dispensing.
* No data interactions between loading to sensing,sorting and dispensing .
* Since the object passes there is material interactions between loading and sensing .
* Since loading and sensing are physically connected there is spatial interaction.
* There is no material interaction and physical connection between loading to sorting and dispensing. 

### Built subsystem  photo:

## Sprint 1 Testing Phase:


### Functionally test report:
* As our requirement  of shape sorting machine we need drop object one by one from the storage.
* So we built the sub system according to our plan.
* So it worked i.e. object is falling one by one from storage.
                                                           

## Sprint 2 building phase:

### Sub system name:
                Sensing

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
* There is no spatial interaction between sensing and dispensing.**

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
* The conveyor was moving in clockwise direction. * 

## Sprint 3 Building Phase:

### Sub system name:
                    Sorting

### Fabrication plan:
* As we are using servo motor,rack and pinion to separate the cubes and the spheres we attached servo motor to foam sheet with the help of screws and nuts.
* Then we gave support to it through  base by attaching it through foam sheet.
* We drilled servo motors fan to attach pinion to it.
* And also we gave support to rack by using foam sheet.
* We attached foam sheet to the base with the help of l-clamps,nuts and screws.


### Interaction Aspect Details:
* There is no data interaction between sorting to loading and dispensing but sorting to sensing there is data interaction.
* Since materials are directly passed from sensing to sorting and sorting to dispensing and also there are physically connected,they have material and spatial interactions.
* There is no material passed from sorting to loading there is no material interaction.
* Since sub system 3 and 1 are not physically connected there is no spatial interaction.
### Program:
* #include <Servo.h>
cconst int d1=2,d2=3,ir=3;
* Servo myservo;  
* int pos = 0;    
* void setup() {
* pinMode(d1,OUTPUT);
* pinMode(d2,OUTPUT);
* pinMode(ir,INPUT);
* myservo.attach(9);
* }

* void loop() {
* movement();
* if(digitalRead(ir)==LOW)
* {
* for (pos = 0; pos <= 180; pos +=3)
* { 
* myservo.write(pos);              
* delay(30);                       
*    }
* for (pos = 180; pos >= 0; pos -=30) 
* { 
* myservo.write(pos);              
* delay(15);                       
* }
* }
* }
* void movement()
* {
* digitalWrite(d1,HIGH);
* digitalWrite(d2,LOW);
* } 


### Built subsystem photo:

## Sprint 3 Testing Phase:

### Functionality test Report:

* As per our requirement when the sensor is senses the cube ,the servo motor should on.
* When the servo starts to rotate 180 degree the pinion which is attached to it should move to and fro accordingly .
* At that time,the rack should push the cube to the dispenser.  So this worked.
* Along this the dc motor should also on.

## Sprint 4 building phase:
  
### Subsystem name:
                Dispenser

### Fabrication plan:
* We required two container to store the object so we made it by using foam sheet.
* One container is for storing cube and another one is for storing sphere.

### Interaction aspect details:
* There is energy interaction between subsystem 4 to loading,sensing and sorting.
* There is no data interaction between dispensing,sensing and sorting.
* There is no material interaction between dispensing to sensing and loading but as the material passes from sorting to dispensing there is material interaction between them.
* Since loading,sensing and dispensing are not physically connected there is no spatial interaction between them but dispensing and sorting are physically connected they have spatial interaction.

### Built subsystem photo:


## Sprint 4 testing phase :

### Functionality test report:

* Overall system is working properly as our requirement.


