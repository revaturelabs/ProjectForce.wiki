[Source Code](https://github.com/revaturelabs/ProjectForce/blob/Testing/force-app/main/default/aura/CreateDataTable)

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
| [TableItemSelectedEvent](https://github.com/revaturelabs/ProjectForce/wiki/TableItemSelectedEvent.evt) | TableItemSelectedEvent |
| [SaveInlineEditsEvent](https://github.com/revaturelabs/ProjectForce/wiki/SaveInlineEditsEvent.evt) | SaveInlineEditsEvent |


**Server-Side Controller**

[TableApexController](https://github.com/revaturelabs/ProjectForce/blob/newDev/ProjectForce/force-app/main/default/classes/TableApexController.cls)