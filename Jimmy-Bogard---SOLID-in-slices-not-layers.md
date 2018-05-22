# SOLID Architecture in Slices not Layers
The initial problem is the increasing complexity of the software during the development which end in the "Big Ball of Mud". This problem can partly solved to split it to smaller parts like micro-services, but the intention of the presentation is also showing where the original problem comes from.
## Real World Case: Layered web application 
The unclear application which is done by 20k lines of code needs go throw all traditional layers to serve one request from the user.
![Traditionaly layered application](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/TheLayeredApplication20k.PNG)
## Traditional approach: n-Tier(n-Layer) layered application
N-tier architecture is also called multi-tier architecture because the software is constructed to have the processing, data management, and presentation functions physically and logically separated. hat means that these different functions are hosted on several machines or clusters, ensuring that services are provided without resources being shared.
1. Presentation-tier: is the user interface which main task is the transform information to something what user can understand.
2. Business-tier: This layer makes the business logic of the application like: processing commands, doing calculations, evaluations and so on.
3. Data-tier: Is the persistence layer which is responsible to store and get the data from database or files. It can consist of Repository and DAL (Data Access Layer)
![nTierArchitecture](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/nTierLayeredApplication.PNG)
For the complex and long developed applications with such a layering there are some cracks int the source like for example following interface of the repository which reads the Person according the ID:

![RWCPersonInterface](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/RWCPersonInterface.PNG)

The interface become too complex and there is not way how to solve the complexity in the future (make like service class) to split the functionality to different objects.

## Defactoring of the layered application
The removing all patterns, hardcoded all necessary logic and colapse all layers to the control layer (MVC). The application does just two functions:
GET - The request the data which needs to be shown to the user
POST - The request the data to be stored on the server.
so **the application is in fact just showing the data and manipulating data**
![BaseLogicInApp](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/WebAppGetPost.PNG)
## CQRS (Command Query Responsibility Segregation)
The rationale is that for many problems, particularly in more complicated domains, having the same conceptual model for commands and queries leads to a more complex model. **The idea is instead keep the same layers for Commands and Queries the architecture can be split to two different models for Command and Query** see:
![CQSR](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/CQSR.PNG)
## The Real Word Case
The mentioned interface does not match to the SOLID rules as the interface contains two responsibilities like seen on the picture: 
![CQ](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/CQRS_forInterface.PNG)
## **QUERY** Concept
There is not only the query which holds the identifier of the needed data, but also some additional information.

**QUERY (data identifier, filter, parameters) -> SERVER**

model of handling of query looks like:

INPUT -> REQUEST_HANDLER -> OUTPUT

there are some open source libraries like MediatR.
The modeling of the INPUT and OUTPUT has been done.

![1](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/QueryInputModel.PNG)
![2](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/QueryOutputModel.PNG)
![3](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/QueryDataModel.PNG)

ORM - Object Relational Mapping 

## **COMMAND** Concept
The input to the command is the binding of the Entity to the Form, but the listing of the properties in the Bind command leads to the problems as they needs to match the fields in the entity.

![4](https://github.com/frisa/SDD_2018_Examples/blob/master/_assets/CommandModeling.PNG)

