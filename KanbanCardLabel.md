## DEPRECATED

[Source Code No Longer In Repo]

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