## Description:<br/>
Provide necessary methods for filtering and returning queried results as a sObject List back to the Javascript controller.  Queries and filter calculations are all done within the server size apex controller.



## Known Issues:<br/>
+ getTrainer at line 162, getRoom at line 338 and getProject at line 508 currently not working
+ getProject method at line 508 was working properly, but was commented out due to the other two not working
+ For getRoom method, the `secondFilterRoomList` at line 353 filters out all the rooms, leaving an index out of bound error later on.  This filter should only filter out trainings that started before the start date parameter passed in
+ getTrainer at line 162 is expected to work, works in testing and anonymous window, need to write JS code to call this method


## Updates:<br/>
10/4/19<br/>
+ Modified the signature of two methods to getLocation(string trainingID) and getTrack(string trainingID)
+ Removed no signature methods getLocation() and getTrack()
+ Modified test class for the new modified methods

10/3/19<br/>
+ Fixed ordering logic for getLocation and getTrack method, the order should show up correctly now

10/2/19<br/>
+ Added getTrack(string SelectedTrack) method, return all tracks with the selected track being the first item
+ Added getLocation(string SelectedLocation) method, return all locations with the selected location being the first item

10/1/19<br/>
+ Removed Start_date__c field reference under Project__c Object
+ Added reference to ProjectStartDate__c field under Training__c Object
+ Modified filter logic to reflect field changes, project filter is now based on ProjectStartDate__c field under Training__c Object

9/30/19
+ added "external" trainer, which shows up for every track and room
+ added "online" locations, returns only "online room" and all tracks
+ added save method, allows user to update existing batch (training) information
+ moved all SOQL queries to the top; all SOQL queries are now called every time the modal initiates
+ tested all methods for positive and as restrictive user
+ 89% test coverage (did not test catching exception)

9/26/19
+ added "getProject(String trackName, Date startDateName)" method to return a list of projects based on track and start date selected
+ added "getRoom(String locationName, Date startDateName)" method to return a list of rooms based on location and start date selected
+ updated "getTrainer(String locationName, String trackName, Date startDateName)" method to return a list of trainers based on location, track, and start date selected

9/25/19
+ added "getLocation()" method to return a List of Locations 
+ added "getTrainer(String locationName)" method to return a list of trainers based on location selected
+ added "getTrack()" method to return a list of Tracks



## References:<br/>
#### name: `getLocation()` <br/> ####
Signature: String `trainingID(optional)` <br/>
Purpose: Return a list of locations based on the 0(1) passed signature. <br/>
Function: reorder the list and set the first value of the list to the location of the `trainingId`<br/>
Return: list of **Location__c** sObjects with selected location being the first item<br/>
<br/>

#### name: `getTrack()` <br/> ####
Signature: String `trainingID(optional)` <br/>
Purpose: Return a list of tracks based on the 0(1) passed signature. <br/>
Function: reorder the list and set the first value of the list to the track of the `trainingId`<br/>
Return: list of **Track__c** sObjects with selected track being the first item<br/>
<br/>

#### name: `getTrainer()` <br/> ####
Signature: String `locationName`, String `trackName`, Date `startDateName`, String `trainingID`(optional)<br/>
Purpose: Filter and return a list of trainers based on the 3(4) passed signatures. External trainer will be available for all locations. <br/>
Function: <br/>
1. Map **Trainer__c** with **start_Date__c**  to `trainerStartDateMap` and obtain the `filterByDateTrainerList` based on `startDateName`.
2. Map **Trainer__c** with **Location__c**  to `trainerLocationMapand` obtain the `filterByLocationTrainerList` based on `locationName`.
3. Map **Trainer__c** with **Track__c**  to `trainerTrackMapobtain` the `filterByTrackTrainerList` based on `trackName`.
4. Filter `filterByDateTrainerList` with `filterByTrackTrainerList` and `filterByLocationTrainerList` and store overlapped trainers to `finalTrainerList`.
5. If `LocationName` is Online return `filterByTrackTrainerList` else return `finalTrainerList`
6. reorder the list and set the first value of the list to the track of the `trainingId`<br/>

Return: list of **Trainer__c** sObjects<br/>
<br/>

#### name: `getProject()` <br/> ####
Signature: String `trackName`, Date `startDateName`, String `trainingID`(optional)<br/>
Purpose: Filter and return a list of projects based on the 2(3) passed signatures. <br/>
Function: 
1. Iterate over `ProjectList` and filter out projects that do not have the same `trackName` and before `startDateName` while making sure sub query size is not 0.
2. reorder the list and set the first value of the list to the location of the `trainingId`<br/>

Return: list of **Project__c** sObjects<br/>
<br/>

#### name: `getRoom()` <br/> ####
Signature: String `locationName`, Date `startDateName`, String `trainingID`(optional)<br/>
Purpose: Filter and return a list of rooms based on the 2(3) passed signatures. <br/>
Function:
1. Map **Room__c** with **start_Date__c**  to `roomStartDateMap` and obtain the `secondFilterRoomList` based on `startDateName`.
2. Filter `filterRoomList` based on `locationName`
4. Iterate over `filterRoomList` and filter out room that are not contained in `secondFilterRoomList`.
3. reorder the list and set the first value of the list to the room of the `trainingId`<br/>
Return: list of **Room__c** sObjects<br/>
<br/>

#### name: `save()` <br/> ####
Signature: Id `trainingId`, string `newTrainerName`, string `newProjectName`, string `newRoomName`, string `newTrackName`, date `newStartDate`<br/>
Return: null<br/>
<br/>
