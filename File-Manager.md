A class that adds file reading/writing to Ravenscript. Files can only be written to and read from a folder created by the plugin.

# Mod Folders
Files generated using this class are located in a "files" folder in the user's BepInEx folder. Files are placed in folders named after the source mod's Steam workshop ID. If a mod does not have an associated workshop item a file will be placed in the 0 folder.

For example [this mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3484102487) the file generated and read by this mod will be located in "Ravenfield Folder/BepInEx/Files/348102487".

# Functions
### `void CreateDirectory(ScriptedBehaviour script, string path)`

Creates a directory in the given path. If no path is given then it will just create the root directory for the mod. No errors will occur even if the directory already exists. Make sure to call this at least once before using any other functions.

```lua
--Create the root directory for a mod.
FileManager.CreateDirectory(self.script,"")
```

### `bool FileExists(ScriptedBehaviour script, string path)`

Checks if the file in the given path exists. If just the file name is given, then this function will only check the root of the folder for the associated mod. Returns true if the file is found, false if it is not.

```lua
if FileManager.FileExists(self.script,"myFile.json") then
	print("My file found!")
end
```

### `void WriteAllText(ScriptedBehaviour script, string path, string content)`

Creates a file in the given path and writes all the given content into it. If the file already exists, then its contents will be overwritten. If only the file name is given, the function will only check and write within the root folder associated with the mod.

```lua
local content = "Hello World"
FileManager.WriteAllText(self.script,"myFile.json", content)
```

### `string ReadAllText(ScriptedBehaviour script, string path)`

Reads the file in the given path. Will return an error if the file in the path does not exist. If only the file name is given, the function will only check the root of the folder associated with the mod

```lua
if FileManager.FileExists(self.script,"myFile.json") then
	local content = FileManager.ReadAllText(self.script,"myFile.json")
        print(content)
end
```