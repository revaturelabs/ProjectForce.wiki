[Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/BacklogInline)

This component is in charge of managing an individual Task on the Task List for the Backlog. 

**Interfaces**

* [flexipage:availableForAllPageTypes](https://developer.salesforce.com/docs/component-library/bundle/flexipage:availableForAllPageTypes/documentation)
* [force:appHostable](https://developer.salesforce.com/docs/component-library/bundle/force:appHostable/documentation)


**Attributes**

| name    | type   | description | default |
|---------|--------|-------------|---------|
| showSaveCancelBtn | boolean | ||
| projects | String[] | store picklist options values ||
| backlogRecord | sobject | | `{'sobjectType':'Backlog__c','Id':'','Story__c' : '','Project__c' : '','StartDateTime__c':'','EndDateTime__c':'','DueDate__c':''}`|
| storyEditMode | boolean || false |
| projectEditMode | boolean || false |
| startEditMode | boolean || false |
| endEditMode | boolean || false |
| dueEditMode | boolean || false |
| projectName | String || v.backlogRecord.Project__r.Name |

**Event Handler**

| name    | value   | action |
|---------|--------|-------------|
| init | this | c.doInit |
 
**Client-Side Controller**

* doInit - Gets the list of projects.
* inlineEdit - Handle when the user is editing a column.
* inlineClose - Handle onblur event for the inlineEditing feature.
* alwaysChange - When an edit is made, enable the Save button
* projectChange - Handle when a different project is selected.

**Server-Side Controller**

* [KanbanProjectApexClass](https://github.com/revaturelabs/ProjectForce/blob/newDev/ProjectForce/force-app/main/default/classes/KanbanProjectApexClass.cls)