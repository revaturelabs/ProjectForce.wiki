[Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/BacklogTab)

This component serves as a container for the Task List and Kanban Backlog views.

**Attributes**

| Name    | Type   |
|---------|--------|
| project | String |

**Event Handler**

*init*
* When the user selects the `View Backlogs` button on the Timeline Modal, a projectId is passed through the URL. This handler retrieves that Id and uses it to populate the Task List and Kanban Backlog views.

**Children Components**

* KanbanAccordion: [Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/BacklogAccordion) | Wiki
* KanbanProject: [Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/KanbanProject) | Wiki

