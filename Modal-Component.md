Filter drop downs:
* Location
* Track
* Date
* These filters have been modified to use the **onchange** event to update every time the a filter drop down is selected.

Selection:
* Trainer
* Project
* Room
* Location
* Track

**Location drop down**: User can select a location.

**Track**: User can select a Track.

***
**Modal**
* Using the SLDS classes designed for modal in a **div** tag using **slds-backdrop** and **slds-backdrop-open**.
* <u>aura:component tag</u>
  * **<u>Must</u>** implement **force:lightningQuickActionWithoutHeader** and **force:appHostable**.
  * The **access** attribute **must** be set to **global**.
* <u>aura:attribute tags</u>
  * Used to define the attribute for the associated selected drop down buttons. 
  * Plural **name** attributes such as **locations** (**NOTE**: Some of the other attribute tags may be similar but take not of the 's' at the end of their names) is used for displaying the list of information to the UI(user interface) as choices to be selected.
  * Singular **name** attributes such as **selectedLocation** is used for:
    * taking in the user input from the UI(user interface).
    * Setting the input in the js controller(client-side controller) and sending the info back to the apex controller(server-side controller).
    * Then updating the UI with the data that is filtered.
* <u>lightning:select tags</u>

