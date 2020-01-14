# Joe

**Accomplished** <br/>
* Created the chart
* Y-Axis, X-Axis with labels
* Query and inserted the data onto Gantt Chart
* Conversion from Date to Integer then Integer to Date
* Got data to show upon hovering over the chart component; unfinished

**What went well?** <br/>
* Query and inserted the data onto Gantt Chart

**What could've gone better?** <br/>
* Chartjs has limitations; one limitation is the data inserted onto the chart can only contain integers, thus, I created a work around by converting the date into 365 days or 366 based on leap years. Then reconvert it back on a array to display the date. If I had the time I would of used a different chart.

***

# Geoffrey Murray
* Created the Chart
 * Populated the chart with information
 * Created Sort Methods
 * Created Filter Methods
 * Created Color Selectors
 * Created Update Method

### What Went Well
* Sort was a rehash of a former assignment, and thus, was pretty easy to shoehorn in.
* Update method didn't take too much effort either.
* Paired Programming helped catch some of the easier fixes early, and having a second voice helped provide another point of view.
* Smaller teams meant less overhead organization requirements. Communication was fast, efficient, and clear.

### What Did Not Go Well
* Deciding on the chart library was difficult.
** This was more due to the library initially chosen didn't inherently include Gantt Chart functionality, and the open-source library that added Gantt Chart functionality was outdated. This led to time wasted working with outdated properties and methods.
* Organizing the files in the format requested was a challenge due to lack of experience creating/working with packages

### Take-aways
* Set up file system early. This way, there's less to move, and fewer consequences to incorrect moves.
* Maintain copies of old code- you never know when a previous project can be modified to suit your needs.
* In initial library scouting, ensure that open-source additions are updated to the most recent version of the library. This prevents time being wasted working with out-dated code.

# Ying
**Accomplished** <br/>
* Updated functionalities of test data factory
* Completed filtering and sorting logic within apex modal controller
* Created chart calculation aura component, as well as the js and apex controller
* Wrote test classes for all apex classes
* worked with integration team to integrate chart component and modal component

#### What went well?<br/>
Integrating the modal action with the chart team went smoothly.  There were a little trouble retrieving the training ID based on chart components clicked, but was able to use getElementsAtEvent(e) method to make it work.  Major bugs are fixed for data factory and modal apex components. <br/>

#### What Did Not Go Well
Default values for project, room and trainer are not loaded from the element clicked.  Code are in modal apex controller, but not connected to the js controller at the moment.  

#### Take Aways
Determine all requirement at the beginning of a sprint.  Added requirements are less likely to get completed on time.  Leave extra time for integration; unexpected bug may error while integration, and more development time may be needed to fix code.



# William Brown
* Created the chart
* Successfully impletmented Chart.js into Lightning Aura
* Modifications to Filter Methods
* Configured Tooltips to present data
* Bug Expert

#### What went well?
Once we were able to add the open source horizontal bar chart, it was easy to see how we can represent our Salesforce data on the chart. Another thing that went extrememly well was implementing pair programming. With pair programming we were able to solve many bugs very quickly.
#### What could've gone better?
During this iteration of Project 3, we faced many challenges and were pretty happy with our results. Some issues that we came across was trying to implement a chart on Lightning. We first tried to use D3 charts and with no results after 2-3 days we decided to move onto Chart.js. Another issue was that Chart.js doesn't have a gantt chart library. So we decided to make a horizontal floating bar chart which worked just as well. Overall just finding a chart to use in Lightning.

# Frank Yang
* Developed apex controller for the modal filter logic
* Created and updated test data factory for development
* Wrote chart calculation component and apex controller
* Tested the apex modal controller 

#### What went well? 
Learned alot from paired programming. Making and improving test data factory. <br/>
#### What could've gone better?
The modal could be more complete. Could use more time. <br/>

# Jabed Hossain

**What we accomplished**

* Completed the Modal actions and the Modal functions 

**What went well?**
* I was able to style the modal with Revature colors.
* Modal was incorporated into the chart component. 
* Modal is able to save changes to the database.
* Passing parameters from one component to another.


**What could’ve gone better?**
* Issues with debugging code and finding what is causing a bug.  


# Vinny
* Created the Data Model.
* Utilized eXtreme programming to create a Modal Component using paired programming.
* Created the Modal to edit the information on the charts.
* Styled the Modal to meet the user requirements.

**What went well?**<br>
When building the modal, the process of development was going very smoothly.
Able to style the modal using CSS to get the correct styling for the requirements easily.

**What could have went better?**<br>
There was an issue where we couldn’t get default values set for Rooms and Trainers.
