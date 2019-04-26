
## Sprint 1 building phase:


### Sub system name:
                    Loading

### Fabrication plan:
                       We used sheet metal to build this phase.We went to workshop to bend the sheet metal to our required shape and to cut the unused part and to solder.We used aluminium square pipe to give support to the storage and we used  -------------     to cut the required part and required shape.we attached storage to the base through nut and bolt.And we connected storage  to stand by using nut and bolt.

### Interaction Aspect Details:


### Built subsystem  photo:

## Sprint 1 Testing Phase:


### Functionally test report:
                            As our requirement  of shape sorting machine we need drop object one by one from storage.So we built the sub system according to our plan.So it worked means object is droping one by one from storage.
                                                           

## Sprint 2 building phase:

Sub system name:
                Sensing

Fabrication plan:
                 For our project of shape sorting machine we used acrylic sheet to give support to the conveyor belt. So we need laser cutting for that.We need sensor stand to give support to the sensor and to block the cube.We used nylon rod to make rotating of conveyor properly.And we connected dc motor through the support of stand to the conveyor to rotate it. 


Interaction Aspect Details:

Program:
#### #include <Servo.h>
### const int d1=2,d2=3,ir=3;
### void setup() {
###  pinMode(d1,OUTPUT);
 ### pinMode(d2,OUTPUT);
  ### pinMode(ir,INPUT);
### Serial.begin(9600);
### }
### void loop() {
 ###      movement();
### Serial.println(ir_state);

 ### }
### void movement()
### {
###  digitalWrite(d1,HIGH);
###  digitalWrite(d2,LOW);
### }

## Built subsystem photo:


## Sprint 2 testing phase:
Functionally test report:
                      * When we run the program of this phase by connecting the wires to arduino ,then by uploading, the dc motor worked and also the ir sensor.
* The conveyor was moving in clockwise direction. * 

## Sprint 3 Building Phase:





