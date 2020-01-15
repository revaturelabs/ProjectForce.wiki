Members document changes and additions here.  Be sure to include time, name, name of the branch and a useful description.

**2 January 2020**

Ben:

Changed ProjectStartDate__c field on Training__c object from a formula to a date type. Added a process to set a default date of three weeks from the end of training. Added End_Date__c field to Training__c.

Brady:

Changed TestDataFactory's name to just DataFactory and updated references to the class in other Apex code. Removed "custompackage.xml".  Adjusted metadata based on what I was retrieving from my org--mostly whitespace changes.

**3 January 2020**

Jonathan:

Removed unused/testing files: Custompackage.xml, NewKanbanCardModal, Test  
Prettied up table names  
Made current projects selected by default when loading the page

Brady:

Updated TestDataFactory with better and more readable code.  It stores all its new records as static members, so calling Delete only deletes the records it created.

Removed useless files as specified in the Asana backlog.  Modified KanbanModal test to improve coverage.

**6 January 2020**

Keaton:

Updated BatchAndProjectTablesHelper.js in function "getUpdatedData" in which input validation is checked for
color hexadecimal values; if the user updates the Color field with an incorrect value, (possibly a malicious CSS injection), the color value will automatically be set to the hexadecimal value for black, #FFFFFF.

Removed useless files as specified in the Asana backlog, as instructed to do so by Ben.

**7 January 2020**

Bailey: 

Updated Apex-Unit-Tests branch. Updated test classes, ModelControllerTest, TableControllerTest, and KanbanProjectTest.

**8 January 2020**

Ben:

Added a Review_Completed__c checkbox field to the Training__c object. Added a Location__c field to the Training__c object; it's a formula field that displays the City__c field of the Location__c object that is related to the Room__c object which is itself related to the Training__c object through a lookup relationship. Edited Training__c page layout to display new fields.

Brady:

Updated several test classes including KanbanProjectTest to bump coverage up to 90%.

**9 January 2020**

Brady:

Worked with Ben to clean up the D3 Javascript a little, focusing on the helper.js.  Changes included reformatting a switch statement to a call that depends on accessing a field as a string index, and removing numerous array variables that seemed to just be buckets for other variables with no other functionality.

**10 January 2020**

Ben:

Reincorporated markup from first sprint for sorting/filtering functionality on Chart on project.

Bailey:

Updated functionality to add new columns, delete columns, and order the columns of a project to the dynamic-columns branch. You select the spot of the order when when you create a column. Added a picklist field on KanbanColumn called Order__c to keep track of the order of columns for each Project. The picklist options are 1-10 so theres a max of 10 columns per project right now.

**12 January 2020**

Ben:

Added functionality to Sort By drop down in newD3Comp to allow the user to change the field that determine how the bars are colored. This involved extending the function runSort in newD3CompController and the function setInitFilterValues in newD3CompHelper. setInitFilterValues sets the aura list attributes that contain all the unique values for a field. Originally, setInitFilterValues populated sets from the field values of the list of all projects, then assigned the values in those sets to lists to be able to assign them to the aura list attributes. To reduce code, it now populates lists from the field values of the list of all projects with all unique values. It also used to JSON.stringify the field values before populating the sets, but this put "double" "quotes" "around" "everything" and annoyed me, so it now just directly assigns the field value.

**13 January 2020**

Ben: 

Reworked convertDate function in newD3CompHelper. They weren't really leveraging built-in JavaScript date functionality and it made the function over 200 lines long; the function is now about 20 lines long and produces the same end result.

Changed the nomenclature of the lists holding Training__c objects in newD3Comp. They used to be tempList and qTraining and the references were unclear. There are now three lists, allTrainings, selectedTrainings, and filteredTrainings. When the component is instantiated, allTrainings is populated with the results of the getTrainings function in GantController, which returns all Training__c records that the user has access to. Whenever a user selects trainings in the BatchAndProjectTables component, selectedTrainings and filteredTrainings are then populated with the selected trainings. filteredTrainings will be used to store the results of filters applied to selectedTrainings. Whenever a new set of filters is applied, selectedTrainings will be referenced to get a clean slate of all the unfiltered, but currently selected trainings to apply filters to.

I'm not quite sure if allTrainings is even necessary, but that's something for a future sprint to decide.

Brady:

Tested and approved various changes from the past few days.  Expanded Data Factory with new Kanban Column object and new required fields.  Removed old validation rules since we figured out how to get required fields to deploy.

Bailey:

Updated Apex-Unit-Tests branch with updated KanbanProjectTest and ChartControllerTest Unit Tests.