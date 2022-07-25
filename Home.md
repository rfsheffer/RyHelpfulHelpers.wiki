# Ryan's Helpful Helpers Wiki

### Steps to install from the marketplace
* Add the plugin from the marketplace [here](https://www.unrealengine.com/marketplace/en-US/product/ryan-s-helpful-helpers)
* Install it to a supported engine
* Load your project which is part of that engine
* Open the Plugins window (Edit->Plugins in UE4) / (Tools->Plugins in UE5)
* Search for "Ryan's helpful helpers" and activate the plugin with the checkbox

### Steps to install from this repo
* In your projects folder ensure there is a "Plugins" folder
* Clone this repo into the "Plugins" folder, the folder should be called "RyHelpfulHelpers"
* Run your project, Unreal should ask you if you want to build the plugin, say Yes.
* The plugin should be successfully installed into your project

### Finding functions in runtime blueprints
Type "RyRuntime" into the blueprint search window and all functions related to this plugins runtime extensions will be shown:
[[https://github.com/rfsheffer/RyansUE4HelpersImages/blob/main/General/FindRuntime.png|alt=Runtime functions]]
### Finding functions in editor blueprints
Type "RyEditor" into the blueprint search window and all functions related to this plugins editor extensions will be shown:
[[https://github.com/rfsheffer/RyansUE4HelpersImages/blob/main/General/FindEditor.png|alt=Editor functions]]

### Components
* [Line Batch Component](https://github.com/rfsheffer/RyHelpfulHelpers/wiki/Line-Batch-Component)

### Runtime function libraries related to:
* [File System Operations](https://github.com/rfsheffer/RyHelpfulHelpers/wiki/File-System-Operations)
* [UObjects ](https://github.com/rfsheffer/RyHelpfulHelpers/wiki/UObjects)
* Animation
* [Math](https://github.com/rfsheffer/RyHelpfulHelpers/wiki/Math)
* Worlds and Levels
* Navigation Systems
* String Manipulation
* Async Asset loading

### Editor function libraries related to:
* [Dialogs (Message, File load and save, object details)](https://github.com/rfsheffer/RyHelpfulHelpers/wiki/Dialog-Helpers)
* Worlds and Levels
* [Notifications](https://github.com/rfsheffer/RyHelpfulHelpers/wiki/Notifications)
* Meshes
* Sound
* UMG Widgets
* Blueprints
* Animation

### Future Feature Development
* Move the Dialog functions to the runtime module for desktop developers
* File Load to String / Bytes
* JSON String to Struct, struct to JSON string
* JSON object and manipulation
* Struct/Object to INI
* INI to Struct/Object
* Array extensions such as sorting functions

Visit us on [discord](https://discord.com/invite/zBXM6VC4r8) to request features, report bugs, or get general support.

See the sub-pages to see some examples of the library functions included. Documentation is being improved over time.