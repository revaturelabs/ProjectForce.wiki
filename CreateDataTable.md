[Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/CreateDataTable)

This component manages a single table; tailored to the callers needs.

**Attributes**

| name    | type   | default |
|---------|--------|---------|
| data | Object ||
| columns | List ||
| queryObject | String ||
| tableHeader | String ||
| queryFields | String[] | ['Id', 'Name'] |
| height | String | 300

**Event Handler**

| name | value | action |
|------|-------|--------|
| init | this | c.doInit |

**Events Fired**

| name | type |
|------|-------|
| [TableItemSelectedEvent](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/TableItemSelectedEvent) | TableItemSelectedEvent |
| [saveInlineEdits](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/SaveInlineEditsEvent) | SaveInlineEditsEvent |


**Server-Side Controller**

[TableApexController](https://github.com/revaturelabs/ProjectForce/blob/newDev/ProjectForce/force-app/main/default/classes/TableApexController.cls)