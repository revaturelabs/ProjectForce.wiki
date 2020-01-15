[Source Code](https://github.com/revaturelabs/ProjectForce/blob/Testing/force-app/main/default/aura/KanbanCard)

This component is in charge of managing an individual card, or Task, on the Kanban board.

**External Libraries**

* [Bulma](https://bulma.io/)

**Attributes**

| name    | type   | description | required
|---------|--------|----------|----------|
| backlog | Backlog__c |  | true |
| backlogId | String | Backlog Id ||
| Story | String | Content of the Backlog(card) |||


**Events Handlers**

| name    | action | value |
|---------|--------|-------|
| init | c.doInit | this |
| change | c.updateStory | v.Story ||


**Children Components**

* KanbanCardLabel: [Source Code](https://github.com/revaturelabs/ProjectForce/blob/Testing/force-app/main/default/aura/KanbanCardLabel) | [Wiki](https://github.com/revaturelabs/ProjectForce/wiki/KanbanCardLabel)

**Client-Side Controller**

* doInit - 
* deleteCard - Takes in the Backlog Id and calls the apex class to delete the card
* updateStory - Takes in the Backlog Id and the story and calls the apex class to update the story field

**Server-Side Controller**

* [KanbanProjectApexClass](https://github.com/revaturelabs/ProjectForce/blob/Testing/force-app/main/default/classes/KanbanProjectApexClass.cls)
