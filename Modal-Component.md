# Modal Description
Modal component allows a user to make adjustments to existing records in the database using filters and make selections using a drop down list. The modal can be made visible by calling the **showModal** function. Modal accepts parameters that are used to set default values.
Here is the link to the Aura source [Modal Component](https://github.com/revaturelabs/ProjectForce/tree/master/PFModalComponent/main/default/aura/modal)

# Modal Drop Downs
**Filters**:
* Location
* Track
* Date
* These filters have been modified to use the **onchange** event to update every time the a filter drop down is selected.

**Selections**:
* Trainer
* Project
* Room
* Location
* Track

**Location drop down**: User can select a location.

**Track**: User can select a Track.

# Modal Action
* Uses `<aura:method>` to call access the JS Controller from inside a **parent** component.

# Details
**Modal**
* Using the SLDS classes designed for modal in a `div` tag using `slds-backdrop` and `slds-backdrop-open`.
* `<aura:component>`
  * **<u>Must</u>** implement `force:lightningQuickActionWithoutHeader` and `force:appHostable`.
  * The `access` attribute **must** be set to `global`.
* `<aura:method tag>`
  * Allows the container component to call a method in this component.
  * Uses the following `attributes`:
    * `name="showModal"`
      * Defines the name for the attribute.
    * `action="{!c.showModal}"`
      * Calls the function to be run from the **JS Controller**.
    * `access="PUBLIC"`
      * Sets the access for the component that you are calling the method for.
* `<aura:attribute>`
  * Used to define the attribute for the associated selected drop down buttons. 
  * Plural `name` attributes such as `locations` (**NOTE**: Some of the other attribute tags may be similar but take not of the 's' at the end of their names) is used for **displaying the list of information** to the UI(user interface) as choices to be selected.
  * Singular `name` attributes such as `selectedLocation` is used for:
    * taking in the user input from the UI(user interface).
    * Setting the input in the **js controller(client-side controller)** and sending the information back to the **apex controller(server-side controller).**
    * Then updating the UI with the data that is filtered.
* `<section tag>`
  * Must have the following attributes:
    * `role="dialog"`
    * `tabindex="-1"`
    * `aria-labelledby="modal-heading-01"`
    * `aria-modal="true"`
    * `aria-describedby="modal-content-id-1"`
    * `class="slds-modal slds-fade-in-open slds-modal_small"`
      * This is used for styling the modal.
      * The `slds-modal_small` describes the size of the modal.
* `<div>`
  1. Used to apply the slds container class to the inside of the modal.
      * `class="slds-modal__container"`
  2. Used to define the styling of the background while the modal is in use.
      * `class="slds-backdrop slds-backdrop_open"`
* `<span>`
  * Used to apply the slds class for styling the space around the content in the modal.
  * `class="slds-modal__content slds-p-around_medium"`
    * This specifies the content inside of the `span` to style it with a certain space.
  * `id="modal-content-id-1"`  
    * The `id` attributes defines an id.
* `<lightning:select>`
  * Used for creating a drop down button.
  * Used for defining the following attributes:
    * `name="selTrack"`
      * Used to specify the name of the lightning tag.
    * `label="Select a Track:"`
      * Used for displaying the label next to the associated drop down.
    * `aura:id="selTrack"`
      * creates an id that can be utilized to specify the certain `lightning:select` tag.
    * `value="{!v.updateTrack}"`
      * Used to receive the information from the attribute set and display the list for the drop down buttons that can be selected.
* `<aura:iteration>`
  * Contains **two attributes**:
    * `items="{!v.updateTracks}"`
      * Receives the list of items back from the **JS controller**.
    * `var="track"`
      * Variable used to **loop** through the iterations and display each item in the list.
  * Contains `<option tags>`:
    * Uses the looping variable mentioned above to set the `text`, `value` and `selected`.
    * `text="{!track.Name}`
      * This is used to have a text that displays the name of the item in the drop down.
    * `value="{!track.Name}"`
      * This is used to get the value of the item in the list.
    * `selected="{!track.selected}"`
      * This is used to get the selected value of the drop down button.
* `<option>`
  * Uses **three attributes**: `text`,`value` and `selected`.
  * `text="{!location.Name}"`
    * Displays the name of the default location.
  * `value="{!location.Name}"`
    * Returns the value for the location.
  * `selected="{!location.selected == v.paramLocation}"`
    * Sets the default value for when the modal is first loaded.
* `<aura:footer>`
  * Used to create a `<footer>` section where we display our buttons.
  * Uses `class="slds-modal__footer"` for styling the footer.
  * Buttons include:
    * **Save**
      * Used to save the input that is selected.
      * `class="slds-button slds-button_brand"`
        * Used to style the save button.
    * **Cancel**
      * Used to close the modal.
      * `class="slds-button slds-button_neutral"`
        * Used to style the cancel button.
    * **"Reviewed/Not-Reviewed" and "Completed/Not-Completed" Toggle Checkboxes**
      * `class="column" class="slds-form-element" class="slds-checkbox_toggle slds-grid"`
        * Used to style the toggle checkbox buttons.
      * Attributes

| Name                | Type        | Description |
|---------------------|-------------|-------------|
|updateReview         |Boolean      |Holds checkbox value from user click|
|trainingStatus       |Training__c  |When updateReview is 'TRUE' this attribute updates the value of Review_Completed__c to 'Checked' on selected record|
|updateProjectComplete|Boolean      |Holds checkbox value from user click|
|projectStatus        |Project__c   |When updateProjectComplete is 'TRUE' this attribute updates the value of ProjectComplete__c to 'Checked' on selected record|

--------------------------------------------------------------------------------------------------------------------------