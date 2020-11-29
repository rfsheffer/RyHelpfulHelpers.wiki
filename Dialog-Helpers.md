With Blutilities we are now able to create powerful editor tools right in blueprints, harnessing blueprint function libraries to create execution flows to solve editor problems. Being able to bring up dialogs to report errors or request user input extends Blutilities in a positive way. Here are a couple of examples of what you can expect from these functions.

## OpenDebugMessageDialog
Create a modal message dialog window
### Blueprint
[[https://github.com/rfsheffer/RyansUE4HelpersImages/blob/main/DialogHelpers/dialog_window.png|alt=Dialog Window Blueprint]]
### Result
[[https://github.com/rfsheffer/RyansUE4HelpersImages/blob/main/DialogHelpers/dialog_window_result.png|alt=Dialog Window Result]]

## OpenFileDialog
Open a file dialog
### Blueprint
[[https://github.com/rfsheffer/RyansUE4HelpersImages/blob/main/DialogHelpers/open_file_dialog.png|alt=Open Dialog Window Blueprint]]

## SaveFileDialog
Save a file dialog
### Blueprint
[[https://github.com/rfsheffer/RyansUE4HelpersImages/blob/main/DialogHelpers/save_file_dialog.png|alt=Save Dialog Window Blueprint]]

## Example Open Files
An example of selecting a bunch of txt file paths and creating a dialog window with the results
### Blueprint
[[https://github.com/rfsheffer/RyansUE4HelpersImages/blob/main/DialogHelpers/multi_file_open_dialog.png|alt=Multi-File Dialog Output]]
## Result
[[https://github.com/rfsheffer/RyansUE4HelpersImages/blob/main/DialogHelpers/multi_file_open_dialog_res1.png|alt=Multi-File Dialog Result]]
[[https://github.com/rfsheffer/RyansUE4HelpersImages/blob/main/DialogHelpers/multi_file_open_dialog_res2.png|alt=Multi-File Dialog Result]]

## OpenMessageDialog
A message dialog with a bunch of button configurations
### Blueprint
[[https://github.com/rfsheffer/RyansUE4HelpersImages/blob/main/DialogHelpers/open_message_dialog.png|alt=Open Message Dialog]]
## Result
[[https://github.com/rfsheffer/RyansUE4HelpersImages/blob/main/DialogHelpers/open_message_dialog_result.png|alt=Open Message Dialog Result]]

## OpenObjectDetailsDialog
Opens a dialog containing a details panel of an object. This is useful for creating your own import windows. An object reference is returned for your object which will be modified based on the users changes made in the details panel.
### Blueprint
[[https://github.com/rfsheffer/RyansUE4HelpersImages/blob/main/DialogHelpers/object_details_bp.png|alt=Details Blueprint]]
### Object (A blueprint derived from Object with custom variables and a struct)
[[https://github.com/rfsheffer/RyansUE4HelpersImages/blob/main/DialogHelpers/object_details_variables.png|alt=Details Object]]
### Result
[[https://github.com/rfsheffer/RyansUE4HelpersImages/blob/main/DialogHelpers/object_details_window.png|alt=Details Window]]