[modalController](https://github.com/revaturelabs/ProjectForce/blob/Testing/force-app/main/default/aura/modal/modalController.js) and [modalHelper](https://github.com/revaturelabs/ProjectForce/blob/Testing/force-app/main/default/aura/modal/modalHelper.js)

# Description

The JavaScript controller handles the Events and calls the functions in JavaScript helper to perform the logic.  The JavaScript Controller and Helper files are within the Aura Component Bundle of the Modal Aura Component.

# JavaScript Controller Functions:

* **showModal**
  * Makes the modal visible by calling the showModal function in the helper.
  * This function initializes all the drop downs with default values.
  * Calls the helper functions (location, track, date, room, trainer, project).
  * can be called using the `<aura:method>` from another component.
  * Shows the modal by calling: showModal, batchByid, and listOfTrackProject functions in the helper.

* **getFilter**
  * Handles the `onchange` event for the modal component.
  * Updates the selection drop downs when a filter option is selected.
  * Calls the helper functions (location, track, room, trainer, project).

* **save**
  * Handles the `onclick` event for the modal save button.
  * Checks to make sure the attributes fields for trainer, project and room is not set to null.
  * Calls the hideModal function in the helper.

* **hideModal**
  * Hides the modal by calling the hideModal function in the helper.

* **openDiv**
  * Uses the classic getElementById JS function that grabs the HTML ID tag; this ID is used to place the location of div tag blocks, these blocks are used to format the positioning of different things displayed.

* **openKanban**
  * Displays the pageReference Aura Attribute used for the Kanban-Board.

* **doInit**
  * This function initializes all the drop downs with default values.
  * runs when the modal is loaded.
  * Calls the helper functions (location, track, date, room, trainer, project).

# JavaScript Helper Functions
* **trainer**
  * Sets the default values for the trainer drop down.
  * Sets the default value of selected trainer to the first value in the list.
  * calls the getTrainer method in the Apex controller using location, Track and start date as parameters.
  * getTrainer returns a list of trainer objects.

* **locationByID**
  * Sets the default values for the location drop down.
  * Sets the default value of selected location to the first value in the list.
  * Get/Select user selected location record from aura page.
  * calls the getLocation method in the Apex controller, no parameters are passed.
  * getLocation returns a list of location objects.

* **trackByID**
  * Sets the default values for the track drop down.
  * Sets the default value of selected track to the first value in the list.
  * Get/Select user selected track record from aura page.
  * calls the getTrack method in the Apex controller, no parameters are passed.
  * getTrack returns a list of track objects.

* **room**
  * Sets the default values for the room drop down.
  * Sets the default value of selected room to the first value in the list.
  * Get/Select user selected Room__c record from aura page.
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

* **batchById**
  * Sets the default values for the batch drop down.
  * Get/Select user selected batch (Training__c) record from aura page.
  * calls the getBatch method in the Apex controller, one parameter is passed, `"{trainingID: String(params.trainingID)}"`.
  * getBatchById returns a batch record in Training__c based on ID.

* **listOfTrackProject**
  * Sets the default values for the list of Project Tracks.
  * calls the getProject method in the Apex controller, two parameters are passed, `"{"trackName": params.paramTrack, "startDateName": params.paramProjectDate}"`.
  * listOfTrackProject returns a list of Project__c records.

* **saveModal**
  * Handles the `onclick` event for the modal save button.
  * passes parameters to the `Save` method in the Apex controller.
  * passes parameters to the `updateCheckBoxStatusRecord` method in the Apex controller.
  * Utilizes the `getProject` and `getBatch` methods in the Apex controller in order to access the IDs of the records in Project__c and Training__c that the User has selected from the Aura Page in the Modal.
  * Gets the IDs of the records in Project__c and Training__c that the user needs to update.
  * Gets the values of the checkboxes "Completed" and "Reviewed" to 'Checked' or 'Unchecked' through JS variables, callbacks, and four Aura Attributes; these values come from the user clicks.
  * If the Save is successful, the current values of the Checkboxes will be updated to the appropriate fields in the Project__c and Training__c objects.
  * Calls a JavaScript function for a toast message if the save is successful, saveModal returns a Boolean value, TRUE for successful, FALSE otherwise.

* **hideModal**
  * Hides the modal by adding the hideModal CSS to the section tag.
  * Removes the backdrop.

* **showModal**
  * Makes the modal visible by adding the backdrop and removing the hideModal CSS.

* **successToast**
  * Displays a toast message notifying the User that the Save was successful. (NOTE: this toast message is necessary for debugging the Save button functionality and user input validation).

* **failToast**
  * Displays a toast message notifying the User that the Save failed. (NOTE: this is also necessary for proper debugging and user input validation).
