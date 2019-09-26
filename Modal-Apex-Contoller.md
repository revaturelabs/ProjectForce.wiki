## Description:<br/>
Provide necessary methods for filtering and returning queried results as a sObject List back to the Javascript controller.  Queries and filter calculations are all done within the server size apex controller.


## Updates:<br/>
9/25/19
+ added "getProject(String trackName, Date startDateName)" method to return a list of projects based on track and start date selected
+ added "getRoom(String locationName, Date startDateName)" method to return a list of rooms based on location and start date selected
+ updated "getTrainer(String locationName, String trackName, Date startDateName)" method to return a list of trainers based on location, track, and start date selected

9/25/19
+ added "getLocation()" method to return a List of Locations 
+ added "getTrainer(String locationName)" method to return a list of trainers based on location selected
+ added "getTrack()" method to return a list of Tracks



## API References:<br/>
name: getLocation()<br/>
signiture: none<br/>
return: list of Location__c sObjects<br/>
SOQL: [SELECT name FROM Location__c];
<br/>

name: getTrack()<br/>
signiture: none<br/>
SOQL: [SELECT name FROM Track__c]<br/>
return: list of Track__c sObjects<br/>
<br/>

name: getTrainer()<br/>
signiture: String locationName, String trackName, Date startDateName<br/>
SOQL: [select name, (select name, room__r.location__r.Name, start_Date__c from trainings__r), (select trackTrainer__r.name from trainerTracks__r) from trainer__c]<br/>
return: list of Trainer__c sObjects<br/>
<br/>

name: getProject()<br/>
signiture: String trackName, Date startDateName<br/>
SOQL: [select name, track__r.name, start_Date__c from Project__c]<br/>
return: list of Project__c sObjects<br/>
<br/>

name: getRoom()<br/>
signiture: String locationName, Date startDateName<br/>
SOQL: [select name, location__r.name , (select start_date__c from trainings__r) from room__c]<br/>
return: list of Room__c sObjects<br/>
<br/>


