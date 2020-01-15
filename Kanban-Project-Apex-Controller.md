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

