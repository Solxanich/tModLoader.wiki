# Warnings:
This method does not support the following:
1) Updating any other data outside of ChangeNotes and the files themselves. This includes cloud metadata, such as the "version" data, stored on the workshop itself. For the most part, this won't affect your mod as the vast majority of data doesn't change after the initial publishing.
2) As a workaround to the versioning issue, you can elect to include the Version at the end of the display name when doing the update. This Version should match that of build.txt. This guide will presume you are using the workaround. If you elect not to use this workaround, you can skip inclusion of "title" field in the .vdf file.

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
 "description" "[quote=GithubActions(Don't Modify)]Version {modversion} built for tModLoader v{tmodloaderversion}[/quote] {Remaining Description}"
}
```
### Final Folder layout using ExampleMod as an example:
![image](https://user-images.githubusercontent.com/59670736/125214950-f5a23a00-e276-11eb-993d-71425a342367.png)

With vdf contents:
```
"workshopitem"
{
 "appid" "1281930"
 "publishedfileid" "2511506043"
 "contentfolder" "D://ExampleFolder/ExampleMod"
 "changenote" "Example Change Notes"
 "description" "[quote=GithubActions(Don't Modify)]Version 1.5.0.1 built for tModLoader v0.12.0.0[/quote] {Remaining Description}"
}
```

## Step 2: Updating the Mod
For simplicity purposes, say you know the Owner account username and password, or have access to it through a secured means.
The owners account username is: myLoginName. The password is: myPassword.

NOTE: At this juncture, you may wish to consider creating a new account for this, so as to be secure on your main account. However, do note that the original account that uploaded the item to Workshop & the account that updates it must match, in addition to that account must own tModLoader on Steam.

You can then use the following CommandLine to initialize the Directory with your login information. Note, be very careful with this program as it can store your credentials in the nearby files! If you have 2 factor authentication, you will be prompted when entering this command.
`steamcmd.exe +login {myLoginName} +quit`

You can then use the following CommandLine input to update the Mod without needing to provide your password/2FA thereafter:
`steamcmd.exe +login {myLoginName} +workshop_build_item {ModName}.vdf +quit`

However, if you are security sensitive you have the option to delete all the files SteamCmd generates, and use the following command anytime you want to update your mod. Likewise, if you login to Desktop Steam elsewise, this will also void the cached credentials. You'll have to provide your password and 2FA each time. 
`steamcmd.exe +login {myLoginName} {myPassword} {Optional:Steam Guard Code} +workshop_build_item {ModName}.vdf +quit`

# Automation information
For those seeking higher levels of integration and automation, you will notice that steamCMD can easily be automated with either batch or bash/shell scripts due to it supporting command line.
Further still, mod building [something about command line mod building].
As such, it is quite feasible to setup a script to perform all the manual actions, for a particular mod, and have it auto-update the mod on Workshop. 

Expanding this concept further to something such as Github Actions, where one can store Password and Username via secrets alongside executing scripts, it becomes significantly easier to auto-build new releases of a mod while having multiple different contributors/collaborators.

## Regarding Login Management
In the future, I'd prefer to see API tokens associated to an account instead of user credentials. If Steam ever makes this possible, please reach out to have this guide updated to use those.
For now, just be smart. Know your risks in using SteamCmd with your Steam account, and plan accordingly.