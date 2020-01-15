[Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/KanbanColumn)

This component is in charge of managing an individual column on the Kanban board for the Backlog object. 

**Attributes**

| name    | type   | required |
|---------|--------|----------|
| title | String | true |
| backlogs | Backlog__c[] | 
| columnId | String |
| backlogId | String |
| projectId | String |
| showDates | boolean |
| startDate | String |
| endDate | String |
| story | String |
| stage | String |
| isOpenAddCard | boolean ||

**Events Fired**

| name    | type   |
|---------|---------|
| droppedOnColumn | c:droppedOnColumn |


**Children Components**

* KanbanCard: [Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/KanbanCard) | [Wiki](https://github.com/revaturelabs/ProjectForce/wiki/KanbanCard)