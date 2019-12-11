[Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/BacklogTab)

This component serves as a container for the Task List and Kanban Backlog views.

**Attributes**

| Name    | Type   | Description |
|---------|--------|-------------|
| project | String | Holds the projectId to be used by children components|

**Event Handler**

| name    | value   | action |
|---------|--------|-------------|
| init | this | c.doInit |

**Children Components**

* BacklogAccordion: [Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/BacklogAccordion) | [Wiki](https://github.com/revaturelabs/ProjectForce/wiki/BacklogAccordion)
* KanbanProject: [Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/KanbanProject) | [Wiki](https://github.com/revaturelabs/ProjectForce/wiki/KanbanProject)

**Client-Side Controller**

* doInit - Retrieves the projectId from the URL and stores the value inside of the `project` attribute.
* refresh - When the `Tasks` tab is selected, this method refreshes the `BacklogAccordion` component.