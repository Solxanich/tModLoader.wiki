# Warnings:
This method does not support the following:
1) Updating any other data outside of ChangeNotes and the files themselves. This includes cloud metadata, such as the "version" data, stored on the workshop itself. 

# Getting Started
This guide assumes the following has already occurred/been procured:
1) Your mod has been published via the in-game Publish option under Develop Mods by the Owner Steam Account. You've discovered that, unfortunately, the Owner Steam account is the only account that can modify the files. 
2) You have access to the mod public info, either online or via downloading it

2a) You will need the "Publish ID" for the item. This can found either as the last number in URL when you access the Workshop page online (for example: 2489412588 in https://steamcommunity.com/sharedfiles/filedetails/?id=2489412588); or by navigating to your Steam Library install location, and flipping through the steamapps\workshop\content\1281930\###### folders. Whichever ###### folder contains your mod, that same ###### is your publish ID. Other online resources for getting this value exist and can be searched at your leisure.

2b) You will need the AppID of tmodloader. This is 1281930.

2c) You will need SteamCMD. https://developer.valvesoftware.com/wiki/SteamCMD

2d) The "Workshop.json" that can be found alongside the .tmod file when downloaded from the Workshop. 

# Manual Guide. Recommended for familiarizing yourself.
## Step 1: Setup files
### Prep the content file folder
1) Build the .tmod file. 
2) Create a folder, suggest called "{ModName}". Name doesn't matter.
3) Place the .tmod file, and its matching "Workshop.json" file inside this folder.

### Create the "{ModName}.vdf" file
1) Create a .txt file, and rename its extension to .vdf
2) Insert the following text in the file:
```
"workshopitem"
{
 "appid" "1281930"
 "publishedfileid" "Your Publish ID"
 "contentfolder" "Path To {ModName} Content Folder"
 "changenote" "Your Change Notes"
}
```
### Final Folder layout using ExampleMod as an example:
![Screenshot 2021-07-11 182642](https://user-images.githubusercontent.com/59670736/125214725-c50dd080-e275-11eb-940a-fed6035ba0b8.png)

With vdf contents:
```
"workshopitem"
{
 "appid" "1281930"
 "publishedfileid" "2511506043"
 "contentfolder" "D://ExampleFolder/ExampleMod Content Folder"
 "changenote" "Example Change Notes"
}
```

## Step 2: Updating the Mod
For simplicity purposes, say you know the Owner account username and password, or have access to it through a secured means.
The owners account username is: myLoginName. The password is: myPassword.

You can then use the following CommandLine input to update the Mod:
`steamcmd.exe +login {myLoginName} {myPassword} +workshop_build_item {ModName}.vdf +quit`

# Automation information
For those seeking higher levels of integration and automation, you will notice that steamCMD can easily be automated with either batch or bash/shell scripts due to it supporting command line.
Further still, mod building [something about command line mod building].
As such, it is quite feasible to setup a script to perform all the manual actions, for a particular mod, and have it auto-update the mod on Workshop. 

Expanding this concept further to something such as Github Actions, where one can store Password and Username via secrets alongside executing scripts, it becomes significantly easier to auto-build new releases of a mod while having multiple different contributors/collaborators.

However, do note that Steam Guard (ie 2 factor authentication) still applies in SteamCmd, so due consideration to this fact may be required.