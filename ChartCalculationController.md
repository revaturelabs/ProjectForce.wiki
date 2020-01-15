[Source Code](https://github.com/revaturelabs/ProjectForce/blob/Testing/force-app/main/default/aura/ChartCalculation/ChartCalculationController.js)

# Description

The JavaScript controller handles the initialization event and calls the functions in JavaScript helper to perform the logic.

# JavaScript Controller Functions:

* **init**
  * Calls the helper functions countProjects, overlappedProjects, and numberOfProjects to get the number of trainings with projects in the future, the number of overlaps for projects (multiple overlapping projects counts as one overlap), and the number of currently active projects, respectively.