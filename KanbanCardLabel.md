## DEPRECATED

[Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/KanbanCardLabel)

This component is in charge of managing an individual card label. Each card can have three labels.

**Attributes**

| name    | type   | required | default |
|---------|--------|----------|---------|
| backlog | Backlog__c | true ||
| labelIndex | Integer | true ||
| showLabel | Boolean | true | false |
| labelColor | String |||

**Events Handlers**

| name    | action | value |
|---------|--------|-------|
| init | c.doInit | this |