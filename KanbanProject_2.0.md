[Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/KanbanProject)

This component is in charge of managing the Kanban board for the Backlog object. 

**Interfaces**

* [flexipage:availableForAllPageTypes](https://developer.salesforce.com/docs/component-library/bundle/flexipage:availableForAllPageTypes/documentation)
* [force:hasRecordId](https://developer.salesforce.com/docs/component-library/bundle/force:hasRecordId/documentation)
* [force:appHostable](https://developer.salesforce.com/docs/component-library/bundle/force:appHostable/documentation)
* [force:lightningQuickAction](https://developer.salesforce.com/docs/component-library/bundle/force:lightningQuickAction/documentation)
* [flexipage:availableForRecordHome](https://developer.salesforce.com/docs/component-library/bundle/flexipage:availableForRecordHome/documentation)

**External Libraries**

* [Bulma](https://bulma.io/)

**Attributes**

| name    | type   | description | default |
|---------|--------|-------------|---------|
| kanbanColumns| KanbanColumn__c[] | | Used to hold the List<KanbanColumn__c> custom object|
| project | String | Project Id ||
| stage | String | | The title of a KanbanColumn__c |
| isOpenAddColumn | boolean | Used to control when the `Add Column` modal is shown. ||
| isOpenDeleteColumn | boolean | Used to control when the `Delete Column` modal is shown. ||

**Event Handler**

| name    | value   | action | event |
|---------|---------|--------|-------|
| init | this | c.doInit ||
| droppedOnColumn || c.droppedHandler | c:droppedOnColumn |


**Children Components**

* KanbanColumn: [Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/KanbanColumn) | [Wiki](https://github.com/revaturelabs/ProjectForce/wiki/droppedOnColumn.evt)

**Client-Side Controller**

* doInit - Gets the Tasks from the server and populates the Kanban board.
* droppedandler - Handles when a Task is dropped on a column.
* openModelAddColumn - Handles when a Column is added to the board.
* openModelDeleteColumn - Handles when a Column is deleted from the board.
* closeModelDeleteTheColumn - Handles closing the Delete column modal.
* closeModalAddColumn - Handles closing the Add Column modal.
* saveCard - saves a new card in appropriate column.

**Server-Side Controller**

* [KanbanProjectApexClass](https://github.com/revaturelabs/ProjectForce/blob/newDev/ProjectForce/force-app/main/default/classes/KanbanProjectApexClass.cls)