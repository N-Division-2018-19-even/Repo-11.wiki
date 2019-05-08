## Sprint 3 Building Phase:

### Sub system name:

 **Sorting**

### Fabrication plan:
* As we are using servo motor,rack and pinion to separate the cubes and the spheres we attached servo motor to foam sheet with the help of screws and nuts.Then we gave support to it through  base by attaching it through foam sheet. We drilled servo motors fan to attach pinion to it.And also we gave support to rack by using foam sheet. We attached foam sheet to the base with the help of l-clamps,nuts and screws.


### Interaction Aspect Details:
* There is no data interaction between sorting to loading and dispensing but sorting to sensing there is data interaction.Since materials are directly passed from sensing to sorting and sorting to dispensing and also there are physically connected,they have material and spatial interactions.There is no material passed from sorting to loading there is no material interaction.Since sub system 3 and 1 are not physically connected there is no spatial interaction.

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

![IMG_20190507_234356](https://user-images.githubusercontent.com/46950948/57322884-3eec2180-7122-11e9-952f-029260908b97.jpg)


## Sprint 3 Testing Phase:

### Functionality test Report:

* As per our requirement when the sensor senses the cube ,the servo motor should on. When the servo starts to rotate 180 degree the pinion which is attached to it should rotate along with wings of servo which is attached to it accordingly . At that time,the rack will move to and fro and it should push the cube to the dispenser.  So this worked. Along this the dc motor should also on and the conveyer starts to rotate.