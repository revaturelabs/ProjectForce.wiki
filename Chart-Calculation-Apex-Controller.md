# Chart Calculation Apex Controller<br/><br/>

[Source Code](https://github.com/revaturelabs/ProjectForce/blob/Testing/force-app/main/default/classes/ChartCalculationController.cls)

## Description <br/>
Controller used for Chart calculation component.  Calculates scheduled batches with a project and overlapping project (same projects assigned to different batches that overlaps).  
<br/><br/>

## Updates <br/>
10/3/19<br/>
+ Added getNumProjects() to count the total number of projects.

10/1/19<br/>
+ Added getTrainingsWithProjects() to count the number of planned batches with a project in the future.
+ Added getOverlappedProject() to count the number of overlaps for projects.
<br/><br/>

## References <br/>
name: getTrainingsWithProjects() <br/>
signature: none <br/>
return: number of training with project in the future  <br/>

name:getOverlappedProject() <br/>
signature: none <br/>
return: number of overlaps for projects (multiple overlapping projects counts as 1 overlap <br/>

name:getNumProjects() <br/>
signature: none <br/>
return: number of projects currently active<br/>