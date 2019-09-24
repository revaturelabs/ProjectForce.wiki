![](https://github.com/revaturelabs/ProjectForce/blob/Jabed/ProjectForceERD.PNG)
![](https://github.com/revaturelabs/ProjectForce/blob/Jabed/Capture.PNG)

Custom Objects and Fields

Location:
* Name
* Address

Room:
Room Number
* Capacity

Track:
* Technology

Project:
* Name
* Details
* Use Cases
* Start Date

Training (Batch):
* Batch Number
* Start Date

Trainer:
* Name

TrainerTrack:
* This is a juncture object that used with two Master-Detail Relationships between Trainer and Track objects.
* Track Trainer is used for the TrainerTrack connected to Track.
* Trainer Track is used for the TrainerTrack connected to Trainer.

