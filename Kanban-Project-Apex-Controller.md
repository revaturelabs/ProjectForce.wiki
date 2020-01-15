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

#### name: `addNewBacklog(String columnId, String story)` <br/> ####
Signature: String `columnId`, String `story` <br/>
Purpose: Add a card to the column with id passed in. Return a List of Backlog__c objects to refresh the view with all current objects <br/>

Return: List<Backlog__c>. All the cards for the column<br/>
<br/>

#### name: `removeCard(String cardId)` <br/> ####
Signature: String `cardId` <br/>
Purpose: Remove a single card from a column <br/>

Return: void  <br/>
<br/>

#### name: `updateColumn(String columnId, String title)` <br/> ####
Signature: String `columnId`, String `title` <br/>
Purpose: Update a column title from user input <br/>

Return: void <br/>
<br/>

#### name: `updateCard(String card, String story)` <br/> ####
Signature: String `card`, String `story` <br/>
Purpose: update a card story with user provided value <br/>

Return: void  <br/>
<br/>
