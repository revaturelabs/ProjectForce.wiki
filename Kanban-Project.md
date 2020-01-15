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
| project | String | Project Id ||
| kanbanColumns | kanbanColumn[] | List of KanbanColumns ||
| selectedValue | String | Value selected from the "status-select" selectbox when deleting a column ||
| kanbanOrder | String[] | List of strings determined by the number of related columns ||
| selectedOrderValue | String | Select spot in the order from the "Order-select" selectbox ||
| stage | String | Column Name ||
| isOpenAddColumn | boolean | Boolean value that determines the first aura:if | false |
| isOpenDeleteColumn | boolean | Boolean value that determines the second aura:if | false |

**Event Handler**

| name    | value   | action | event |
|---------|---------|--------|-------|
| init | this | c.doInit ||
| droppedOnColumn* || c.droppedHandler | c:droppedOnColumn |
*Commented Out

**Children Components**

* KanbanColumn: [Source Code](https://github.com/revaturelabs/ProjectForce/blob/Testing/force-app/main/default/aura/KanbanColumn) | [Wiki](https://github.com/revaturelabs/ProjectForce/wiki/droppedOnColumn.evt)

**Client-Side Controller**

* doInit - Gets the related columns and the order options from the server.
* droppedandler - Handles when a Task is dropped on a column (Commented Out).
* openModel - opens the model for adding a column, changes isOpenAddColumn to true
* closeModal - closes the model for adding a column, changes isOpenAddColumn to false
* openModelDeleteTheColumn - opens the model for deleting a column, changes isOpenDeleteColumn to true
* closeModelDeleteTheColumn - closes the model for deleting a column, changes isOpenDeleteColumn to false
* saveColumn - Takes in the project id, stage(Or Column name), and order and calls the apex class to insert a Column record
* deleteColumn - Takes in the column id and calls the apex class to delete the column

**Server-Side Controller**

* [KanbanProjectApexClass](https://github.com/revaturelabs/ProjectForce/blob/Testing/force-app/main/default/classes/KanbanProjectApexClass.cls)