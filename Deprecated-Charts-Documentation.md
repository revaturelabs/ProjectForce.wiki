## DEPRECATED

# Documentation for JavaScript Chart
 The designing of the chart is through  [chart.js](https://github.com/chartjs/Chart.js/releases/tag/v2.8.0 ).   
Gantt chart source code referenced in this document can be found at [codepen](https://codepen.io/pursianKatze/pen/OmbWvZ )
##  **Getting Started**
_Required files:_
 [chart.js](https://github.com/chartjs/Chart.js/releases/download/v2.8.0/Chart.js)<br/>
* Save that as a static resource (As of 2 January, currently saved as a static resource in [source](https://github.com/revaturelabs/ProjectForce/tree/newDev/ProjectForce/force-app/main/default/staticresources/ChartJS.js))
***
# Components:
* _Chartcomponent.cmp_
* _ChartComponent.css_
* _ChartComponentController.js_
* _ChartComponentHelper.js_
* GanttController.apxc

***
###  Chartcomponent.cmp
 * Calls the apex controller, and javascript controller (GanttController.apxc, ChartComponentController.js)
      - Calls Chart.js static resource. 
      - Set filter section, sorting and color.
      - Displays Gantt Chart.

***
### GanttComponent.css 
* Adds styling to the page.

***
### ChartComponentController.js

* Client side controller
  - Array that takes an integers and returns a date
  - Event function upon click that lets you update the data and save/update changes
  - Charts options; yAxis/XAxis/Hover/Display
  - Calls apex controller method.
  - Runs sort function based on clickevent.
  - Applies color changes based on clickevent.
  - Runs filters based on clickevent.
  - Calls helper function to create chart.
***
### ChartComponentHelper.js
 - Bubble sorts based on filter
 - Creates chart
 - Updates data
 - Converts dates into integers
 - Runs filter and applies colors
***
### GanttController.apxc
 - Queries database for **_Name_**, **_TrainingId_**, **_project_**, **room**, **_trainer_**, **_startDate_** , and **_location_**. 

      

