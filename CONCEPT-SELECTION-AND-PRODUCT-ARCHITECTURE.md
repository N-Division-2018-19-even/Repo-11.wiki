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
|Affordable|6|-|+|Datum|-|
|+ score||17|53|0|17|
|- score||13|0|0|13|
|Total||4|53|0|4|

## Justification of Pugh chart:- 

| Design Idea No. | Objective | Score Given | Justification |
-|-|-|-
| 1. |   Power supply | 0 | Since both require power to work|
|  | Material used | 9 | Compared to datum the material used here is not complex |
| | Productive | 8 | compared to datum it's working is not complicated |
|  | Maintenance | -7 | It cannot be well maintained | 
| | Affordable | -6 | It is expensive|
| 2. | Power supply | 0 | equal importance is given to both datum and design idea 2  |
| | Material used | 18 | material used  here is not complex an working of it is simple  |
| | Productive | 16 | Its working is more easier than datum and it worth's |
| | Maintenance | 7 | Here maintenance is easy because it is of smaller size and the component used are simple one |
| | Affordable | 6  | here it is inexpensive compared to datum |  
| 3. | Power supply |  0 |   |
|  | Material used | 0 |  |
| Productive | 0 |  |
| | Maintenance | 0 |  |
| | Affordable | 0 | |
| 4 | Power supply | 0 |Both given equal importance because both require power to work |
| | Material used | 9  | Here we use simple components than in datum |
| | Productive | 8 | As compared to datum it's working is easy |
| | Maintenance | -7 | It is not easy to maintain as compared to datum |
| | Affordable | -6 | it is expensive as compared to datum |

## Selected Design : 

The best concept selected is Design Idea 2 :- 
                                            It consumes less power for the completion of the process . The components used for this are not expensive and we use less components to build it.The maintenance is also easier compared to the other ideas . Also it is productive compared to others . It is also feasible.

![ds2](https://user-images.githubusercontent.com/46957281/52835749-d0448c80-310d-11e9-988d-1deb929b9da0.jpg)


## Clustering of sub-function and functions into subsystems  in glass box/function tree:


![cluster](https://user-images.githubusercontent.com/46962832/53017428-f3f13500-3475-11e9-8014-f677f93313f4.png)


IDENTIFIED LIST OF SUBSYSTEMS : 

|Sl. No.|SUB SYSTEM NAME|  |
-|-|-
|1|Loading| Sai Prasanna |
|2 | Sensing | Sharadhi.K.B |
| 3 | Sorting | Samarth Vernekar |
|4 | Dispensing | Monisha Keni |

## Functional tree Vs Component hierarchy:

|![functional tree](https://user-images.githubusercontent.com/46962832/52522302-6198a680-2ca9-11e9-9ecb-74f13864071d.png)| ![components](https://user-images.githubusercontent.com/46962832/53218135-f4115080-3680-11e9-8d9c-2a18f3c31f36.png) |
-|-

## System Interaction Details Table:

| | Sub system 1 | | |
-|-|-|-
| | Sub system 2 | Sub system 3 |Sub system 4 |
| Energy interaction | yes | Yes | yes |
| Data interaction | No | no | no |
| Material interaction | yes | No | No |
|Spatial interaction | yes | no | no | 


### Justification:
                **There is electrical energy interaction between all four sub systems like loading,sensing,sorting and dispensing.No data interactions between loading to sensing,sorting and dispensing . Since the object passes there is material interactions between loading and sensing . Since loading and sensing are physically connected there is spatial interaction.There is no material interaction and physical connection between loading to sorting and dispensing. **


| | Sub system 2 | | |
-|-|-|-
| | Sub system 1 | Sub system 3 | Sub system 4 |
| Energy interaction |yes | yes |  yes |
| Data interaction |no | yes| no |
| Material interaction | yes | yes | No |
| Spatial interaction | yes | yes | no | 


### Justification:
                   **Since there is energy supply is required for all sub systems there is energy interaction between sensing to loading,sorting,dispensing.There is no data interaction between sensing to sorting and dispensing.There is data interaction between sensing and sorting as they notify the object is sensed. As the material is moved from loading to sensing there is material interaction between it.Then it is passed through sensing to sorting they have material interaction.There is no direct material interaction between sensing to dispensing.Since the sensing unit is directly connected to loading and sorting unit there is spatial interaction between them.There is no spatial interaction between sensing and dispensing.**




| | Sub system 3 | | |
-|-|-|-
| | Sub system 1| Sub system 2 | Sub system 4 |
| Energy interaction | yes | yes | yes |
| Data interaction | no | yes | no |
| Material interaction | No | yes | yes|
| Spatial interaction | no | yes | yes |


### Justification:
                   **There is energy interaction between sorting to loading,sensing and dispensing since every subsystem need power to work.There is no data interaction between sorting to loading and dispensing but sorting to sensing there is data interaction.Since materials are directly passed from sensing to sorting and sorting to dispensing and also there are **
**physically connected,they have material and spatial interactions.There is no material passed from sorting to loading there is no material interaction. Since sub system 3 and 1 are not physically connected there is no spatial interaction.**
                  
   



| | Sub system 4 | | |
-|-|-|-
| | Sub system 1 | Sub system 2 | Sub system 3 |
| Energy interaction | yes | yes | yes |
| Data interaction | yes | no | no |
| Material interaction | No | No | yes|
| Spatial interaction | no | no | yes |  


### Justification:
                  **There is energy interaction between subsystem 4 to loading,sensing and sorting.There is data interaction between dispensing and loading because it notifies the completion of process and there is no data interaction between dispensing,sensing and sorting.There is no material interaction between dispensing to sensing and loading but as the material passes from sorting to dispensing there is material interaction between them.Since loading,sensing and dispensing are not physically connected there is no spatial interaction between them but dispensing and sorting are physically connected they have spatial interaction.**


