**PROBLEM DEFINITION VERSION 1.3**

" **In a cargo warehouse there is need of sorting different packages based on shape and color. The warehouse manager is wishing to automate this process.Design a innovative,interactive shape sorting machine which should be affordable,productive,well-maintained,the machine should work through the power supply and the material used is cardboard .The cost of the machine should not exceed Rs 4000/-,object should be sorted is sphere of diameter 5 cm and cube of side 5 cm,should store 10 objects. The machine should sort 1 object at a time , it should sense the shape of the object ,the storage is required before sorting,the products separated are collected through compartments and the machine should give notification when the sorting process is completed.**"

## Black Box Representation : ##

| SI.No | INPUT | OUTPUT |
-|-|-|
| 1. | Electrical Energy | Light |
| 2. | Unsorted objects (sphere and cube ) | sorted objects |
| 3. | Data | Notification |

![black box](https://user-images.githubusercontent.com/46962832/52698856-66f03c80-2f9a-11e9-94e3-ffb1ba79b5ce.png)

## Main Functions of a System:

1. Loading : to accept and store the object before sorting.
2. Controlling unit : the process of sensing and sorting of a shape controlled by power. 
3. Dispensing unit : which dispense and stores the sorted objects (sphere and cube).

## User Interaction and System Behavior Table :                                                                                          
                                        
||**Loading**||                                     
 -|-|-|           
|Steps|USER ACTION|SYSTEM BEHAVIOUR|                                                                                                         
|1| |Indicate container empty to user|                                                                          
|2|Loading Objects||                                                       
|3|| Accept objects ( sphere and cube ) |                                  
|4|| Store objects (sphere and cube ) |                     
||**Controlling Unit**||                                           
|steps|USER ACTION|SYSTEM BEHAVIOUR|                                 
|1|Input signal to start sorting||                                    
|2||Move objects on conveyor belt|                                 
|3||sense the shape of the object|                                                     
|4||Sort the objects on the basis of shape|                             
||**DISPENSER**||                                                      
|Steps|USER ACTION|SYSTEM BEHAVIOUR|                                                           
|1||Collect the sorted objects in different container|                                            
|2||Notify when the sorting is completed|                                                                  
|3||Move the filled container|                                                                  
|4|Collect the container||                                                                        

## Functional Tree : ##

![functional tree](https://user-images.githubusercontent.com/46962832/52522302-6198a680-2ca9-11e9-9ecb-74f13864071d.png)

## Glass Box Representation : ##


![glass box representation](https://user-images.githubusercontent.com/46962832/52522333-f69b9f80-2ca9-11e9-9831-de04190e1d5a.png)


###  Morphological Chart :  

|SL no|FUNCTIONS|MEAN 1|MEAN 2|MEAN 3|MEAN 4|                                                               
-|-|-|-|-|-                                                    
|1.|Sense shape of objects|Automatic sensing by programming|Controlling through touch screen|Commanding through voice recorder| using sensors |                                             
|2.|Sort Shapes|Robotic Arm|Piston|Clips| Mechanical push                                                                  
|3.|Notify|Light|Sound|Stop Sorting| LED display|                                                           
|4.|Dispenser|Mechanical push|Gate|Slider| compartments |                                                             

## Minimum Four Concepts :

## Design Idea 1:

![idea 1](https://user-images.githubusercontent.com/46962832/52650529-6d39d680-2f10-11e9-917d-05240c13b83a.jpg)

#### -> Shape sorting using sensor and conveyor belt .
#### -> Hand operated trigger.
#### -> Storing sorted objects using compartments.

## Design Idea 2:

![idea 2](https://user-images.githubusercontent.com/46962832/52652254-ce16de00-2f13-11e9-856f-3c45911856e0.jpg)

#### -> Objects(sphere and cube ) stored before sorting.
#### -> Sensor will sense the shape and then sorted and conveyer belt required for moving objects.
#### -> Sorted objects are stored using compartment.


## Design Idea 3:

![idea 3](https://user-images.githubusercontent.com/46962832/52690373-6d26ee80-2f83-11e9-814a-d72060f0ceeb.jpg)

#### -> Funnel type storage before sorting.
#### -> Two conveyors used here,one for moving objects to get sensed and sorted ,and other for hold storage boxes to separate sorted objects.
#### -> Box type compartment will be there in conveyer 1 to hold only one object in one compartment.   

## Design Idea 4:


![idea 4](https://user-images.githubusercontent.com/46962832/52652586-6a40e500-2f14-11e9-91ee-6f269e1c1aa8.jpg)


#### -> Sorting using sensor and four conveyer belts
#### -> Objects sorted are stored in compartment which is attached to conveyer belt.
#### -> Sorted objects again get sorted if the container contains mixed shapes.

