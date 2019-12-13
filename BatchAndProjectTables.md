[Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/BatchAndProjectTables)

This component displays various metrics on the status of projects.

**Attributes**

| name    | type   |
|---------|--------|
| trainingsWithProjects | Integer |
| overlappedProjects | Integer |
| numberOfProjects | Integer |

**Event Handler**

| name | value | action |
|------|-------|--------|
| init | this | c.doInit |

**Server-Side Controller**

[ChartCalculationController](https://github.com/revaturelabs/ProjectForce/blob/newDev/ProjectForce/force-app/main/default/classes/ChartCalculationController.cls)