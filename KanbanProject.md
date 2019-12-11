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
| backlogs | Backlog[] | ||
| project | String | Project Id ||
| showDates | boolean | | true |
| startDate | String |||
| endDate | String |||
| stage | String |||
| story | String |||
| label1 | String |||
| label2 | String |||
| label3 | String |||
| color1 | String |||
| color2 | String |||
| color3 | String |||
| isOpen | boolean | Used to control when the `Add Card` modal is shown. ||

**Event Handler**

| name    | value   | action | event |
|---------|---------|--------|-------|
| init | this | c.doInit ||
| droppedOnColumn | c:droppedOnColumn | c.droppedHandler |

 

**Children Components**

* BacklogInline: [Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/BacklogInline) | [Wiki](https://github.com/revaturelabs/ProjectForce/wiki/BacklogInline)

**Client-Side Controller**

* doInit - Gets the Tasks from the server and populates the Task List.
* handleOpenClose - When the `Story` column header is selected, expand all of the accordions.
* filter - Handles when user wants to filter.
* sort - Handles when user wants to sort.
* saveEdits - Persist the changes made from the user when using inline editing.

**Server-Side Controller**

* [KanbanProjectApexClass](https://github.com/revaturelabs/ProjectForce/blob/newDev/ProjectForce/force-app/main/default/classes/KanbanProjectApexClass.cls)