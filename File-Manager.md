A class that adds file reading/writing to Ravenscript.

# Mod Folders
Files generated using this class are located in a "files" folder in the user's BepInEx folder. Files are placed in folders named after the source mod's Steam workshop ID. If a mod does not have an associated workshop item a file will be placed in the 0 folder.

For example [this mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3484102487) the file generated and read by this mod will be located in "Ravenfield Folder/BepInEx/Files/348102487".

# Functions
### bool FileExists(ScriptedBehaviour script, string path)
Checks if the file in the given path exists. If just the file name is given, then this function will only check the root of the folder for the associated mod. Returns true if the file is found, false if it is not.

```
if FileManager.FileExists(self.script,"myFile.json") then
	print("My file found!")
else
```