## Description:<br/>
Provide necessary methods for filtering and returning queried results as a sObject List back to the Javascript controller.  Queries and filter calculations are all done within the server size apex controller.


## Updates:<br/>
9/25/19
+ text

9/25/19
+ added "getLocation()" method to return a List of Locations 
+ added "getTrainer(String locationName)" method to return a list of trainers based on location selected
+ added "getTrack()" method to return a list of Tracks



## API References:<br/>
name: getLocation()<br/>
signiture: none<br/>
return: list of Location sObjects<br/>
<br/><br/><br/>

name: getTrack()<br/>
signiture: none<br/>
return: list of Track sObjects<br/>

name: getTrainer()<br/>
signiture: String locationName, String trackName, Date startDateName<br/>
return: list of Trainer sObjects<br/>
<br/><br/><br/>

name: getProject()<br/>
signiture: String trackName, Date startDateName<br/>
return: list of Project sObjects<br/>
<br/><br/><br/>

name: getRoom()<br/>
signiture: String locationName, Date startDateName<br/>
return: list of Room sObjects<br/>
<br/><br/><br/>


