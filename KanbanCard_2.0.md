[Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/KanbanCard)

This component is in charge of managing an individual card, or Task, on the Kanban board.

**External Libraries**

* [Bulma](https://bulma.io/)

**Attributes**

| name    | type   | required |
|---------|--------|----------|
| backlog | Backlog__c | true |
| backlogId | String | |
| Story | String | ||


**Events Handlers**

| name    | action | value |
|---------|--------|-------|
| init | c.doInit | this |
| change | c.updateStory | v.Story ||


**Children Components**

* KanbanCardLabel: [Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/KanbanCardLabel) | [Wiki](https://github.com/revaturelabs/ProjectForce/wiki/KanbanCardLabel)