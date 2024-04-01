# MyClaimsController

Controller for managing the customer's claims.

Author: Jiaye Chen

## Fields:
- `Dayofac_Datepicker`: DatePicker for selecting the day of the accident.
- `atfault_col`: TableColumn for indicating whether the customer was at fault in the claims table.
- `claimID_col`: TableColumn for displaying claim IDs in the claims table.
- `clientname_lbl`: Label for displaying the client's name.
- `clm_table`: TableView for displaying claims.
- `dam_lbl`, `dam_lbl1`, `dam_lbl11`: Labels for displaying damage information.
- `damage_col`: TableColumn for displaying damage information in the claims table.
- `datefilled_col`: TableColumn for displaying the date filed in the claims table.
- `datefilled_lbl`: Label for displaying the date filled.
- `description_textarea`: TextArea for entering claim description.
- `fault_checkbox`: CheckBox for indicating fault in the accident.
- `notes_textarea`: TextArea for entering additional notes.
- `status_col`: TableColumn for displaying the status of claims in the claims table.
- `submit_btn`: Button for submitting the claim.
- `timeofac_col`: TableColumn for displaying the time of the accident in the claims table.
- `timeofac_txtfield`: TextField for entering the time of the accident.
- `totalled_checkbox`: CheckBox for indicating whether the vehicle is totaled.
- `totalled_col`: TableColumn for indicating whether the vehicle is totaled in the claims table.
- `typeofdamage_choicebox`: ChoiceBox for selecting the type of damage.

## Methods:

**initialize(URL url, ResourceBundle resourceBundle):** Method to initialize the controller. It populates the claims table with data from the Model.

**populateClaimsTable():** Method to populate the claims table with data from the Model. It sets up cell factories for displaying LocalDateTime values in a formatted manner.

## Usage Notes:

This class controls the functionality of managing the customer's claims. It displays the list of claims associated with the customer, including claim ID, damage information, date filed, status, whether the customer was at fault, whether the vehicle is totaled, and the time of the accident. The customer can enter additional information such as the day of the accident, description, notes, and select the type of damage before submitting the claim.
