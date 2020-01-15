# TestDataFactory Class <br/><br/>

## Description <br/>   
   Run the method createTestData(integer numOfRecords) to generate data in the org.
   It creates the following records:
   
   	- 3 predetermined Tracks if you don't have them already
   	- 4 predetermined Locations if you don't have them already
   	- N-1 Trainers with names "Test Trainer (0-n)" and one with name "External"
   	- N TrainerTracks, one connecting to each trainer, N/3 connected to each Track (using math.mod)
   	- N Rooms, N/4 connected to each Location (using math.mod), numbered 100+(0-n)
   	- N/2 Projects with names "Test Project (0-n/2)", N/6 connected to each Track (indexed via TrainerTrack)
   	- N Trainings with the following attributes:
   		> Name "Test Training (0-n)"
   		> Connected to one trainer
   		> Connected to that trainer's track
   		> Connected to a project in that track (we map a list of projects to a track to ensure this)
   		> Batch Number between 1000 and 1000+n
   		> Start Date between 5 days from today and 5+n days from today
   		> Batch Size between 10 and 20 (N/10 evenly in each amount, using math.mod)
   		> Color and Batch Duration are set to defaults, e.g. orange and 10 weeks respectively
	- 1.5*N Kanban Columns, three for each project: one with label 'To Do', one with 'Doing', one with 'Done'
   	- Three lists of Tasks for each project, to be exact:
   		> Between 0 and 10 (staggered, using math.mod) Tasks with story "Test" connected to 'To Do' column for that project
   		> Between 0 and 10 (staggered, using math.mod) Tasks with story "Test" connected to 'Doing' column for that project
   		> Between 0 and 10 (staggered, using math.mod) Tasks with and story "Test" connected to 'Done' column for that project
   		> A total of something like 16.5 tasks per project, with much variance
   		> 8.25*N tasks in total inserted in the org, with much variance
   	
   Run the method deleteTestData() to delete all records within the org that DataFactory generated.

<br/><br/>
## Updates <br/>

1/15/20 <br/>
+ DataFactory v2.0
+ Renamed to "DataFactory" rather than "TestDataFactory"
+ Refactored "deleteTestData()" to only delete records which the factory itself created
+ Added functionality to populate KanbanColumn object; each Project has 3 kanban columns by default
+ Each KanbanColumn is related to many Backlogs (aka tasks); DataFactory adds 1-10 tasks for each column
+ Tracks, locations, and stages (now KanbanColumn labels) are now lists which you can modify to add/change the data you create (appears to be a fix from 1.2)
+ Removed all Math.random() elements; everything is based on iterated values 0-n, using Math.mod() where applicable
+ Modified the fields we added to reflect new required fields
+ Removed "External" trainer
+ Improved algorithms for project/track, project/trainer, task/column and column/project assignment using maps.
+ Moved code for creating trainers and locations to new private methods outside of createTestData() (note: this isn't necessary)
+ DataFactory does not add new trainers and locations if they've already been initialized (i.e., if they've already been added to the org) (this is also worthy of changing or removing)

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