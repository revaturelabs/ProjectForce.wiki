[Source Code](https://github.com/revaturelabs/ProjectForce/tree/Testing/force-app/main/default/aura/BacklogAccordion)

This component is in charge of managing the Task List for the Backlog. 

**Interfaces**

* [flexipage:availableForAllPageTypes](https://developer.salesforce.com/docs/component-library/bundle/flexipage:availableForAllPageTypes/documentation)
* [force:appHostable](https://developer.salesforce.com/docs/component-library/bundle/force:appHostable/documentation)


**Attributes**

| name    | type   | description | default |
|---------|--------|-------------|---------|
| records | List | | [] |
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

* BacklogInline: [Source Code](https://github.com/revaturelabs/ProjectForce/wiki/BacklogInline)
(https://github.com/revaturelabs/ProjectForce/commit/5a02e6152c965aa4667c41a16a1ca513f1c5002d#diff-7de839c967ac40041031b9c8a34877c0) | [Wiki]
**Client-Side Controller**

* doInit - Gets the Tasks from the server and populates the Task List.
* handleOpenClose - When the `Story` column header is selected, expand all of the accordions.
* filter - Handles when user wants to filter.
* sort - Handles when user wants to sort.
* saveEdits - Persist the changes made from the user when using inline editing.

**Server-Side Controller**

* [KanbanProjectApexClass](https://github.com/revaturelabs/ProjectForce/blob/newDev/ProjectForce/force-app/main/default/classes/KanbanProjectApexClass.cls)