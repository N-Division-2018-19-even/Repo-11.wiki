### WEIGHTS ASSIGNED TO PRIORITISED OBJECTIVES : 

| OBJECTIVES | WEIGHTAGE |                                       
-|-                                                        
| Material | 9 |                                       
| Power Supply | 10 |                         
| Productive | 8 |                       
| Maintenance | 7 |                           
| Affordable | 6 |                                         

### PUGH CHART : 

|OBJECTIVES|WEIGHT-AGE|DESIGN IDEA 1|DESIGN IDEA 2|DESIGN IDEA 3|DESIGN IDEA 4|
-|-|-|-|-|-
|Material used|9|+|++|Datum|+|
|Power supply|10|0|0|Datum|0|
|Productive|8|+|++|Datum|+|
|Maintenance|7|-|+|Datum|-|
|Affordable|6|-|-|Datum|-|
|+ score||17|47|0|17|
|- score||13|6|0|13|
|Total||4|41|0|4|

## Justification of Pugh chart:- 

| Design Idea No. | Objective | Score Given | Justification |
-|-|-|-
| 1. |   Power supply | + | It consumes less power to complete the process than datum |
|  | Material used | 0 | Both in datum and in this we use same cardboard material  |
| | Productive | -- | compared to datum it's working is complicated |
|  | Maintenance | - | It cannot be well maintained | 
| | Affordable | - | It is expensive|
| 2. | Power supply | ++ | It consumes very less power as compared to datum |
| | Material used | 0 | In both designs also same objects are used |
| | Productive |++ | The datum is more complicated and it is not worth as compared to this |
| | Maintenance | ++ | Here maintenance is easy because it is of smaller size and the component used are simple one |
| | Affordable | ++ | here it is inexpensive compared to datum |  
| 3. | Power supply |  0 | It consumes high power to complete the work |
|  | Material used | 0 | Here we use same material like other designs |
| Productive | 0 |  The working of the machine is also complicated and it's efficiency is less |
| | Maintenance | 0 | It is difficult to maintain the whole device |
| | Affordable | 0 | It is expensive as compared to other designs |
| 4 | Power supply | + | It uses less power to work |
| | Material used | 0 | we are using same material (cardboard) |
| | Productive | - | It cannot be rated high compared to datum |
| | Maintenance | + | It is easy to maintain the device as it is not too much complicated |
| | Affordable | + | it is inexpensive as compared to datum |

## Selected Design : 

The best concept selected is Design Idea 2 :- 
                                            It consumes less power for the completion of the process . The components used for this are not expensive and we use less components to build it.The maintenance is also easier compared to the other ideas . Also it is productive compared to others . It is also feasible.


## Clustering of sub-function and functions into subsystems  in glass box/function tree:


![cluster](https://user-images.githubusercontent.com/46962832/53017428-f3f13500-3475-11e9-8014-f677f93313f4.png)


IDENTIFIED LIST OF SUBSYSTEMS : 

|Sl. No.|SUB SYSTEM NAME|
-|-
|1|Loading|
|2|Sensing|
|3|Sorting|
|4|Dispensing|

## Functional tree Vs Component hierarchy:


## System Interaction Details Table:

| | Sub system 1 | | |
-|-|-|-
| | Sub system 2 | Sub system 3 |Sub system 4 |
| Energy interaction | yes | Yes | yes |
| Data interaction | No | no | no |
| Material interaction | yes | No | No |
|Spatial interaction | yes | no | no | 


### Justification:
                   There is electrical energy interaction between all four sub systems like loading,sensing,sorting and dispensing.No data interactions between loading to sensing,sorting and dispensing . Since the object passes there is material interactions between loading and sensing . Since loading and sensing are physically connected there is spatial interaction.There is no material interaction and physical connection between loading to sorting and dispensing. 


| | Sub system 2 | | |
-|-|-|-
| | Sub system 1 | Sub system 3 | Sub system 4 |
| Energy interaction |yes | yes |  yes |
| Data interaction |no | yes| no |
| Material interaction | yes | yes | No |
| Spatial interaction | yes | yes | no | 


### Justification:
                   Since there is energy supply is required for all sub systems there is energy interaction between sensing to loading,sorting,dispensing.There is no data interaction between sensing to sorting and dispensing.There is data interaction between sensing and sorting as they notify the object is sensed. As the material is moved from loading to sensing there is material interaction between it.Then it is passed through sensing to sorting they have material interaction.There is no direct material interaction between sensing to dispensing.Since the sensing unit is directly connected to loading and sorting unit there is spatial interaction between them.There is no spatial interaction between sensing and dispensing.




| | Sub system 3 | | |
-|-|-|-
| | Sub system 1| Sub system 2 | Sub system 4 |
| Energy interaction | yes | yes | yes |
| Data interaction | no | yes | no |
| Material interaction | No | yes | yes|
| Spatial interaction | no | yes | yes |


### Justification:
                   There is energy interaction between sorting to loading,sensing and dispensing since every subsystem need power to work.There is no data interaction between sorting to loading and dispensing but sorting to sensing there is data interaction.Since materials are directly passed from sensing to sorting and sorting to dispensing and also there are 
physically connected,they have material and spatial interactions.There is no material passed from sorting to loading there is no material interaction. Since sub system 3 and 1 are not physically connected there is no spatial interaction.
                  
   



| | Sub system 4 | | |
-|-|-|-
| | Sub system 1 | Sub system 2 | Sub system 3 |
| Energy interaction | yes | yes | yes |
| Data interaction | yes | no | no |
| Material interaction | No | No | yes|
| Spatial interaction | no | no | yes |  


### Justification:
                  There is energy interaction between subsystem 4 to loading,sensing and sorting.There is data interaction between dispensing and loading because it notifies the completion of process and there is no data interaction between dispensing,sensing and sorting.There is no material interaction between dispensing to sensing and loading but as the material passes from sorting to dispensing there is material interaction between them.Since loading,sensing and dispensing are not physically connected there is no spatial interaction between them but dispensing and sorting are physically connected they have spatial interaction.


