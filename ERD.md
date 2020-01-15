![](https://github.com/revaturelabs/ProjectForce/blob/Jabed/ProjectForceERD.PNG)
![](https://github.com/revaturelabs/ProjectForce/blob/Jabed/Capture.PNG)
Picture: https://github.com/revaturelabs/ProjectForce/blob/images/img/ProjectForceSprintThreeERD.PNG

***

Custom Objects and Fields

Location:
* Name
* Address

Room:
Room Number
* Capacity
* Location - Master Detail to Location

Track:
* Technology

Project:
* Track - Master Detail to Track
* Name
* Details
* Use Cases

Training (Batch):
* Batch Number
* Start Date
* Project Start Date
* Batch Duration
* Location - Formula Field that references the city field in Location
* Project - Lookup to Project
* Room - Lookup to Room
* Track - Master Detail to Track
* Trainer - Master Detail to Trainer

Trainer:
* Name

TrainerTrack:
* This is a juncture object that used with two Master-Detail Relationships between Trainer and Track objects.
* Track Trainer is used for the TrainerTrack connected to Track.
* Trainer Track is used for the TrainerTrack connected to Trainer.

KanbanColumn:
* Label
* Order
* Project - Master Detail to Project

Backlog: (Card)
* KanbanColumn - Master Detail to KanbanColumn

CardLabel:
* 

