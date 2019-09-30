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

* **action for save button**
  * Handles the **onclick** event for the modal save button.

* **action for cancel button**
  * Handles the **onclick** event for the modal cancel button.

***
**<u>modalHelper.JS Functions:</u>**
* **trainer**
  * Sets the default values for the trainer drop down.
  * Sets the default value of selected trainer to the first value in the list.
  * calls the getTrainer method in the Apex controller using location, Track and start date as parameters.
  * getTrainer returns a list of trainer objects.

* **location**
  * Sets the default values for the location drop down.
  * Sets the default value of selected location to the first value in the list.
  * calls the getLocation method in the Apex controller, no parameters are passed.
  * getLocation returns a list of location objects.

* **track**
  * Sets the default values for the track drop down.
  * Sets the default value of selected track to the first value in the list.
  * calls the getTrack method in the Apex controller, no parameters are passed.
  * getTrack returns a list of track objects.

* **room**
  * Sets the default values for the room drop down.
  * Sets the default value of selected room to the first value in the list.
  * calls the getRoom method in the Apex controller using location and start date as parameters.
  * getRoom returns a list of room objects.

* **project**
  * Sets the default values for the project drop down.
  * Sets the default value of selected project to the first value in the list.
  * calls the getProject method in the Apex controller using track and start date as parameters.
  * getProject returns a list of project objects.

* **date**
  * Sets the default value for start date to today's date if the value is null.
  * Instantiates a new date object and sets the date for today.
