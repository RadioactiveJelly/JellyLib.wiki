`!!!This wiki is under construction!!!`

# Welcome to the JellyLib wiki!
JellyLib is a Ravenscript extension that requires BepInEx. It's highly recommended to already be familiar with Ravenscript itself as this wiki will only cover the features of the plugin. 

This project is still in active development. If you are making use of this plugin for mutators/scripting please keep an eye on the changes made to the repository.

# Getting Started
JellyLib on its own does not change any game mechanics. It's main purpose is to extend Ravenscript's capabilities. To start using this plugin for mod development you will only need to install the plugin via BepInEx.

Before doing anything in your script it's recommended to do a check if the plugin is installed and active. To do this you can use the [Extensions](https://ravenfieldgame.com/ravenscript/api/Extensions.html) class from the vanilla API. See below for an example. Do note that the name provided is case sensitive. In the case of this plugin, use "jellylib" as the extension name.

```lua
if Extensions.Get("jellylib") == false then
	print("jellylib not found. This mutator will not work.") 
	return 
end
```