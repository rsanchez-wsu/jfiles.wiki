Main controller for the server user interface.

Package: [[gui|gui-package]]

### Member VAriables

* '@FXML VBox root' - Default value NULL.
* '@FXML UserListViewController userListViewController' - Default value NULL.
* '@FXML TextArea consoleOutput' - Default value NULL.

Private:

* 'JFilesServer server' - Default value NULL.
* 'static int PORT' - Default value 9786

### Functions

#### + public void initialize(URL lodation, ResourceBundle resources)

Parameters:

* 'location'
* 'resources' - resources for initialization.

Initializes the Server Application Controller.

#### + public void exit()

Called when the program requests to exit.
