[Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/BacklogAccordion)

This component is in charge of managing the Task List for the Backlog. 

**Interfaces**

* [flexipage:availableForAllPageTypes](https://developer.salesforce.com/docs/component-library/bundle/flexipage:availableForAllPageTypes/documentation)
* [force:hasRecordId](https://developer.salesforce.com/docs/component-library/bundle/force:hasRecordId/documentation)
* [force:appHostable](https://developer.salesforce.com/docs/component-library/bundle/force:appHostable/documentation)


**Attributes**

| name    | type   | description | default |
|---------|--------|-------------|---------|
| record | List | | [] |
| recordsBackup | List | | [] |
| categories | String[] | | ['To Do', 'Doing', 'Done'] |
| project | String |||
| criteria | String |||
| order | String |||
| showSaveCancelBtn | boolean || false |

**Aura Methods**

* refresh - Called from the [BacklogTab](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/BacklogTab) component when the Task view is selected.


**Event Handler**

| name    | value   | action |
|---------|--------|-------------|
| init | this | c.doInit |
 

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