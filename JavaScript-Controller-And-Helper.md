**<u>Description</u>**

The JavaScript controller handles the Events and calls the functions in JavaScript helper to perform the logic.
***
**<u>modalController.JS Functions:</u>**
* **init**
  * This function initializes all the drop downs with default values.
  * runs when the modal is loaded.
  * Calls the helper functions (location, track, date, room, trainer, project).

* **getFilter**
  * Handles the **onchange** event for the modal component.
  * Updates the selection drop downs when a filter option is selected.
  * Calls the helper functions (location, track, room, trainer, project).
***
**<u>modalHelper.JS Functions:</u>**
* **trainer**
  * Sets the default values for the trainer drop downs
  * Sets the default value of selected value to the first value in the list.
  * calls the getTrainer method in the Apex controller using location, Track and start date as parameters 
  * getTrainer returns a list of trainer objects
