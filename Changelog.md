Members document changes and additions here.  Be sure to include time, name, name of the branch and a useful description.

**2 January 2020**

Changed ProjectStartDate__c field on Training__c object from a formula to a date type. Added a process to set a default date of three weeks from the end of training. Added End_Date__c field to Training__c.

Currently in branch admin-addons as of 2 January.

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