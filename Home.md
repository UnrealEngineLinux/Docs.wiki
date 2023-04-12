to be sorted...

### Marketplace/Engine Download 

Official Engine Builds can be found on the Epic Website [https://www.unrealengine.com/en-US/linux](https://www.unrealengine.com/en-US/linux)

Consider using [Epic Asset Manager](https://flathub.org/apps/details/io.github.achetagames.epic_asset_manager) for your download needs, which enables you to download Assets, Plugins and automates the extraction of older Engine Versions from Epic Docker Images.


### Bridge Plugin Fix 
If you are unable to login due to special characters in username/password use Virtual Keyboard/US layout to work around the issue

## Troubleshooting
### To regenerate project files on Linux run:
`<PATH TO UE>/GenerateProjectFiles.sh -Game <PATH TO PROJECTS>/<ProjectName>/<ProjectName>.uproject`

### To build the project for Editor (Fixes: Missing Modules error)
`<PATH TO UE>/Engine/Build/BatchFiles/Linux/Build.sh Linux Development -Project=<PATH TO PROJECTS>/<ProjectName>/<ProjectName>.uproject -TargetType=Editor`

### To build a plugin
`<PATH TO UE>/Engine/Build/BatchFiles/RunUAT.sh BuildPlugin -Plugin=<path to .uplugin> -Package=<output path for compiled plugin>`

### To Compile all blueprints
`<PATH TO UE>/Engine/Binaries/Linux/UE4Editor-Cmd <PATH TO PROJECTS>/<ProjectName>/<ProjectName>.uproject -run=CompileAllBlueprints`

### Crash reporter
in `~/.config/Epic/Epic Games/KeyValueStore.ini` add 
```
[Unreal Engine/Identifiers]
AccountId=<your account uuid>
```
the AccountId can be found at the top of the account settings at [epicgames.com](https://www.epicgames.com)

### Loading times
glibc version 2.35 is now available on most linux distributions by default

for older distributions/glibc versions there are patches available which improve the loading time of the unreal editor significantly
[source patches](https://patchwork.sourceware.org/project/glibc/list/?q=17645&archive=both&state=*) note that there is 1/2 and 2/2 parts.
[Ubuntu PPA ](https://launchpad.net/~slonopotamus/+archive/ubuntu/glibc-dso)

### Arabic /Tamil font issue 
If you are using arch just install xorg-fonts-misc and it's dependencies. 
If you are on debian install xorg-x11-fonts and xorg-x11-fonts-misc.
further informations can be found here: [https://answers.unrealengine.com/questions/1032285/view.html](https://answers.unrealengine.com/questions/1032285/view.html)

### Clean source 
`make UnrealEditor ARGS=-clean`

### Avoiding Engine Association issues
`~/.config/Epic/UnrealEngine/Install.ini` stores engine locations by GUIDs, anything else is converted to GUID before its used. 

The file required to edit is `~/.config/Epic/UnrealEngineLauncher/LauncherInstalled.dat`

`Install.ini` example:
```
[Installations]
```

`LauncherInstalled.dat` example:
```
{
    "InstallationList": [
        {
            "AppName": "UE_5.1",
            "InstallLocation": "/opt/UnrealEngine"
        }
    ]
}
```




# Debugging 
.sym file is for callstacks
.debug files are used when you want to actually attach a debugger to the server