## Description:<br/>
Server controller class for JS Client controllers. Contains methods for CRUD operations on Cards and Kanban Columns. 


## Updates:<br/>
1/15/2020 <br/>
New methods are :
* getKanbanColumns(String project), getOrderOptions(String project), addNewColumn(String stage, String project, String order), removeColumn(String label, String project), addNewBacklog(String columnId, String story), removeCard(String cardId), updateColumn(String columnId, String title), updateCard(String card, String story). 


## References:<br/>
#### name: `getKanbanColumns(String project)` <br/> ####
Signature: String `project` <br/>
Purpose: Return a list of KanbanColumn__c(the columns) objects <br/>

Return: list of **KanbanColumn__c** sObjects related to the selected project <br/>
<br/>

#### name: `getOrderOptions(String project)` <br/> ####
Signature: String `project` <br/>
Purpose: Return a list of column order options for the current kanban board <br/>

Return: list of **String** order options <br/>
<br/>

#### name: `addNewColumn(String stage, String project, String order)` <br/> ####
Signature: String `project`, String `stage`, String `order` <br/>
Purpose: Return a single kanban column which is inserted in the DB <br/>

Return: A **KanbanColumn__c** object that was inserted<br/>
<br/>

#### name: `removeColumn(String label, String project)` <br/> ####
Signature: String `label`, String `project` <br/>
Purpose: Remove a single column from the kanban board <br/>

Return: void  <br/>
<br/>

