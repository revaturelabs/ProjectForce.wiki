[Source Code](https://github.com/revaturelabs/ProjectForce/tree/Testing/force-app/main/default/aura/KanbanColumn)

This component is in charge of managing an individual column on the Kanban board for the Backlog object. 

**Attributes**

| name    | type   | description | required
|---------|--------|----------|----------|
| title | String | Kanban Column Label | True |
| backlogs | Backlog__c[] | List of Cards ||
| columnId | String | Column Id, passed through from Kanban Project ||
| backlogId | String | Backlog Id ||
| projectId | String | Project Id ||
| showDates | boolean | Boolean that determines aura:if, default is true ||
| startDate | String |||
| endDate | String |||
| story | String | Description of Kanban Card ||
| stage | String |||
| isOpenAddCard | boolean | Boolean that determines aura:if, default is false ||

**Events Fired**

| name    | type   |
|---------|---------|
| droppedOnColumn* | c:droppedOnColumn |
Commented Out*

**Children Components**

* KanbanCard: [Source Code](https://github.com/revaturelabs/ProjectForce/blob/Testing/force-app/main/default/aura/KanbanCard) | [Wiki](https://github.com/revaturelabs/ProjectForce/wiki/KanbanCard)

**Client-Side Controller**

* doInit - Gets list of the related Backlogs(Cards) for the column.
* saveCard - Takes in the story and Column Id and calls the apex class to insert a Backlog (Card).
* updateColumnName - Takes in the Column Id and Title and calls the spex class to update the Label__c field on KanbanColumn

**Server-Side Controller**

* [KanbanProjectApexClass](https://github.com/revaturelabs/ProjectForce/blob/Testing/force-app/main/default/classes/KanbanProjectApexClass.cls)