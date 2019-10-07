# Documentation for JavaScript Chart
 The designing of the chart is through  [chart.js](https://github.com/chartjs/Chart.js/releases/tag/v2.8.0 ).   
Gantt chart source code referenced in this document can be found at [codepen](https://codepen.io/pursianKatze/pen/OmbWvZ )
##  **Getting Started**
_Required files:_
 [chart.js](https://github.com/chartjs/Chart.js/releases/download/v2.8.0/Chart.js)
***
_components:_
 ### Chartcomponent.cmp
 ### ChartComponent.css
 ### ChartComponentController.js
### ChartComponentHelper.js
### GanttController.apxc
***
#  Chartcomponent.cmp
 * calls the apex controller, and javascript controller (GanttController.apxc, ChartComponentController.js)
      - calls Chart.js static resource. 
      - set filter section, sorting and color.
      - Displays Gantt Chart.

***
# GanttComponent.css 
* Adds styling to the page.

***
# ChartComponentController.js

* Client side controller
  - Array that takes an integers and returns a date
  - Event function upon click that lets you update the data and save/update changes
  - Charts options; yAxis/XAxis/Hover/Display
  - calls apex controller method.
  - runs sort function based on clickevent.
  - applies color changes based on clickevent.
  - runs filters based on clickevent.
  - Calls helper function to create chart.
***
# ChartComponentHelper.js
 - bubble sorts based on filter
 - creates chart
 - updates data
 - converts dates into integers
 - runs filter and applies colors
***
# GanttController.apxc
 - Queries database for Name, TrainingId, project, room, trainer, startDate, and location. 

      

