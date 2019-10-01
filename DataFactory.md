# TestDataFactory Class <br/><br/>

## Description <br/>
Run "createTestData(integer NumOfRecords)" method to generate records on Trainer__c,Track__c, Location__c, Room__c, TrainerTrack__c, Projects__c and Training__c objects.  Number of records can be specified by changing the signature of the method.  Locations and tracks can be inputed into the location and tracks section of the apex class. 
<br/><br/>
Run "deleteTestData()" method to remove generated records.
<br/><br/>
## Updates <br/>

10/1/19<br/>
+ DataFactory v1.2
+ Added batchDuration__c and ProjectStartDate__c under training__c Object
+ Removed Start_Date__c field from Project__c object
+ Projects are now randomly assigned to a batch with the same tracks
+ Track lists are now broken;  do not modify track list to add new tracks
+ Record sizes should be 20+ to get better distribution of data

9/30/19<br/>

+ DataFactory v1.1
+ Added "External" trainer, which should be available for every track and location
+ Optimized room assignment algorithm
+ DataFactory v1.0
+ Added "Online" for locations and "Online Room" for rooms
+ Matched Track__c field in Project__c for Training__c and TrainerTrack__c
+ Added deleteTestData() method to remove all generated records by createTestData()

9/27/19<br/>
+ Matched Track__c field in Training__c and TrainerTrack__c

9/26/19<br/>
+ Added Start Date field to Project__c and Training__c records
+ Training__c start date will be 0-30 days from today
+ Project__c start date will be 30-60 days from today
<br/>

9/25/19<br/>
+ Modified location records-it should only generate records based on locations put in
+ Modified Room records to randomly select a location for a master-detail relationship
<br/><br/>

9/24/19
+ Creates the following object records (specify the number of desired records with (numOfRecords) variable.
    + Trainer__c
    + Track__c
    + Location__c
    + Room__c
    + TrainerTrack__c
    + Projects__c
    + Training__c
<br/><br/>
## References <br/>
name: createTestData() <br/>
signature: integer numOfRecords <br/>
return: null <br/>

name:deleteTestData() <br/>
signature: none <br/>
return: null <br/>