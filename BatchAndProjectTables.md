[Source Code](https://github.com/revaturelabs/ProjectForce/blob/Testing/force-app/main/default/aura/BatchAndProjectTables/BatchAndProjectTables.cmp)

This component serves as a container for the Batch and Project tables.

**Attributes**

| name    | type   | default |
|---------|--------|---------|
| tableHeight | String | 300 |
| selectedBatchIds | List ||
| color | String | C307C3 |
| tableReadyStatus | Integer | 0 ||

**Event Handler**

| name | event | action |
|------|-------|--------|
| TableItemSelectedEvent | [TableItemSelectedEvent](https://github.com/revaturelabs/ProjectForce/wiki/TableItemSelectedEvent.evt) | c.handleItemSelectedEvent |
| saveInlineEdits | [SaveInlineEditsEvent](https://github.com/revaturelabs/ProjectForce/wiki/SaveInlineEditsEvent.evt) | c.handleSaveInlineEditsEvent |
| TableInitCompleteEvent | 

**Children Components**

* 2x CreateDataTable: [Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/CreateDataTable) | [Wiki](https://github.com/revaturelabs/ProjectForce/wiki/CreateDataTable)

**Server-Side Controller**

[TableApexController](https://github.com/revaturelabs/ProjectForce/blob/newDev/ProjectForce/force-app/main/default/classes/TableApexController.cls)