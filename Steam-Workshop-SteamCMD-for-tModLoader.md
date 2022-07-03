# Warnings:
This method puts your steam credentials at higher risk. There is no way to ignore this fact; please be safe as such!

# Getting Started
This guide assumes the following has already occurred/been procured:
1) Your mod has been published via the in-game Publish option under Develop Mods by the Owner Steam Account. You've discovered that, unfortunately, the Owner Steam account is the only account that can modify the files. 
2) You have access to the mod public info, either online or via downloading it

2a) You will need the "Publish ID" for the item. This can found either as the last number in URL when you access the Workshop page online (for example: 2489412588 in https://steamcommunity.com/sharedfiles/filedetails/?id=2489412588); or by navigating to your Steam Library install location, and flipping through the steamapps\workshop\content\1281930\###### folders. Whichever ###### folder contains your mod, that same ###### is your publish ID. Other online resources for getting this value exist and can be searched at your leisure.

2b) You will need the AppID of tmodloader. This is 1281930.

2c) You will need SteamCMD. 

3) You've looked at how ExampleMod publishing is done here: https://github.com/tModLoader/tModLoader/blob/1.4/.github/workflows/build.yml

# Guide to publishing via SteamCMD (requires scripting knowledge)
## Step 1: Setup files
### Get tModLoader
1) Download SteamCMD from https://developer.valvesoftware.com/wiki/SteamCMD and place in a folder called 'Publishing/SteamCMD'
2) Run SteamCMD with command line arguments to install tmodloader's 1.4-stable branch:
```
steamcmd.exe +force_install_dir ../tmod +login anonymous +app_update 1281930 +quit
```
3) Wait for SteamCMD to finish downloading tmodloader. This can take a few minutes. It will place tmodloader files in a folder called 'Publishing/tmod'

### Prep Mod
1) Download the copy of your published files to so you don't upset your preview/stable/old file copies
Bash Script:
```
publishid="2615761271"
steamcmd.exe +force_install_dir "Publishing/Mod" +login anonymous +workshop_download_item 1281930 $publishid +quit
```
2) Your existing mod files should now be found at the following location. Verify presence.
```
publishedfolder=Publishing/Mod//steamapps/workshop/content/1281930/$publishid
```
3) Write your new version information to build.txt `<version> >> <path>/build.txt`

## Step 2: Build
1) Calculate your 'ciprep' launch arguments:
```
ciprep="-ciprep \"<changenotes>\" -publishedmodfiles \"$publishedfolder\" -uploadfolder \"<where all the files should end up at end of github run>\"
```
2) Calculate and export your ExtraBuildModFlags launch arguments to the active terminal:
```
ExtraBuildModFlags="$ciprep -tmlsavedirectory <path>
```
3) Run `dotnet build` on your project: 
```
dotnet build <myproject>.csproj --nologo
```

## Step 3: Upload
1) Setup SteamCMD with the account that can publish. Explicit instructions aren't provided - it is up to you to ensure account security is maximized. tModLoader's build.yml contains one possible option in its 'Setup Authentication Files' step.
2) Use the following bash script based on the assumption that the working directory is the one provided earlier as `-uploadfolder`. 
```
echo "Attempting to publish ExampleMod"
echo publish.vdf contents:
cat publish.vdf
echo workshop.json contents:
cat Workshop/workshop.json
steamcmd +login "${{ secrets.STEAM_USERNAME }}" "${{ secrets.STEAM_PASSWORD }}" +workshop_build_item "<uploadfolderPath>/publish.vdf" +quit
echo publish.vdf contents:
cat publish.vdf
echo Done
```
3) You are done! Cleanup the workspace as required.

## Regarding Login Management
This subjects your steam credentials to be at elevated risk since they are needed to be able to publish the mod.
If using this in any online capabilities, please be smart and cautious so you can defend your credentials to the fullest.