# ProjectForce Wiki <br/>
## Overview 
For component based package installation use the following instructions<br/>
Steps to install the packages: 
1. Create a fresh dev hub.
2. Overwrite the package.xml
3. Install PFBaseObject Package
4. Install PFModalComponent Package
5. Install PFChartCalculation Package
6. Install PFChartComponent Package
7. Run the testDataFactory class in PFModalComponent Package to create test records

## Overview
Steps to install the package with full application:
1. Create a new ORG.
2. Clone [Full Package](https://github.com/revaturelabs/ProjectForce/tree/Pushes-Everything)
3. Create a new unlocked package.
4. Install package to new ORG.
5. Make a new tab with the newD3comp component
6. Make a new custom app and add the newD3comp tap to the app.

## Chart Component
Chart component displays the gantt chart with records from the database. Contains information like batch, project name, project trainer, start date. Let the user filter, sort or change the color of the gant chart. <br/>
[Charts Documentation](https://github.com/revaturelabs/ProjectForce/wiki/Charts--Documentation) <br/>

## Modal Component
Modal component allows a user to make adjustments to existing records in the database using filters and make selections using a drop down list. The modal can be made visible by calling the showModal function. Modal accepts parameters that are used to set default values.<br/>
[Modal Component](https://github.com/revaturelabs/ProjectForce/wiki/Modal-Component) <br/>
[Modal Apex Controller](https://github.com/revaturelabs/ProjectForce/wiki/Modal-Apex-Contoller)<br/> 
[Modal JavaScript controller](https://github.com/revaturelabs/ProjectForce/wiki/Modal-JavaScript-Controller-And-Helper) <br/>

## Data Factory
Data Factory allows a user to easily create and delete test data, as well as mass delete existing test records.  The method createTestData can be called to create data and deleteTestData can be used to remove all existing data.  The data factory can also be used in unit testing to create test data.<br/>
[Data Factory](https://github.com/revaturelabs/ProjectForce/wiki/DataFactory) <br/>

## Daily Stand Ups Iteration One
Tracks the progress of the batch working on ProjectForce during its first iteration of development.<br/>
[Daily Stand Ups Iteration One](https://github.com/revaturelabs/ProjectForce/wiki/Daily-Standups) <br/>
[First Iteration Retrospective](https://github.com/revaturelabs/ProjectForce/wiki/Retrospect)