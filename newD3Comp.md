[Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/newD3Comp)

This component serves as a container for the Task List and Kanban Backlog views.

**Interfaces**

* [force:appHostable](https://developer.salesforce.com/docs/component-library/bundle/force:appHostable/documentation)
* [flexipage:availableForAllPageTypes](https://developer.salesforce.com/docs/component-library/bundle/flexipage:availableForAllPageTypes/documentation)
* [force:hasRecordId](https://developer.salesforce.com/docs/component-library/bundle/force:hasRecordId/documentation)
* [flexipage:availableForRecordHome](https://developer.salesforce.com/docs/component-library/bundle/flexipage:availableForRecordHome/documentation)
* [forceCommunity:availableForAllPageTypes](https://developer.salesforce.com/docs/component-library/bundle/forceCommunity:availableForAllPageTypes/documentation)
* [force:lightningQuickActionWithoutHeader](https://developer.salesforce.com/docs/component-library/bundle/force:lightningQuickActionWithoutHeader/documentation)

**External Libraries**

* [ChartJS](https://www.chartjs.org/)

**Attributes**

| name    | type   | default |
|---------|--------|---------|
| qTraining | List ||
| tempList | List ||
| dasChart | Object ||
| Tracks | Set ||
| StartDates | List ||
| Locations | Set ||
| UserColors | List ||
| DisplayColors | List ||
| today | date | "" |

**Event Handler**

| event | action |
|-------|--------|
| BatchInformationEvent | c.handleBatchInformationEvent |

**Children Components**

* modal: [Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/modal) | [Wiki](https://github.com/revaturelabs/ProjectForce/wiki/modal)
* BatchAndProjectTables: [Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/BatchAndProjectTables) | [Wiki](https://github.com/revaturelabs/ProjectForce/wiki/BatchAndProjectTables)
* canvas: [Source](https://www.w3schools.com/graphics/canvas_intro.asp)
* ChartCalculation: [Source Code](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/aura/ChartCalculation) | [Wiki](https://github.com/revaturelabs/ProjectForce/wiki/ChartCalculation)