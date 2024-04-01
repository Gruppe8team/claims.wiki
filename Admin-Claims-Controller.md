# AdminClaimsController
Controller for managing the display of changelog in the admin panel.

Author: Jiaye Chen

## Class Attributes:

**changelog:** A TextArea for displaying the changelog content.

## Initialization Method:

**initialize(URL url, ResourceBundle resourceBundle):** Method invoked to initialize the controller after its root element has been completely processed.

## Utility Method:

**loadChangeLogFile():** Method to load the changelog file and display its content in the TextArea.

## Usage Notes:

This class serves as the controller for displaying the changelog in the admin panel.
It loads the changelog file and displays its content in the TextArea.
In case of any error while loading the changelog file, it displays an error alert.
