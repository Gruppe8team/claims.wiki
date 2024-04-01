# ClaimCellController Class
Controller for managing individual claim cells in a user interface.

Author: Jiaye Chen

## Class Attributes:

**accident_lbl:** A Label for displaying information about the accident related to the claim.

**claimid_lbl:** A Label for displaying the ID of the claim.

**claimstat_lbl:** A Label for displaying the status of the claim.

**clientid_lbl:** A Label for displaying the ID of the client associated with the claim.

**damage_lbl:** A Label for displaying information about the damage covered by the claim.

**datefiled_lbl:** A Label for displaying the date when the claim was filed.

**name_lbl:** A Label for displaying the name associated with the claim.

**claim:** An instance of the Claims class representing the claim to be displayed.

## Constructors:

**public ClaimCellController(Claims claim):** Constructor for creating a ClaimCellController object with a specified claim.

## Initialization Method:

**initialize(URL url, ResourceBundle resourceBundle):** Method invoked to initialize the controller after its root element has been completely processed.

## Usage Notes:

This class serves as the controller for individual cells representing claims in a user interface.
It initializes labels with information from the provided claim object.
