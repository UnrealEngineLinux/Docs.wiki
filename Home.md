to be sorted...

### Assets/Plugins/Engine Download

Official Engine Builds can be found on the Epic Website [https://www.unrealengine.com/en-US/linux](https://www.unrealengine.com/en-US/linux)

Consider using [Epic Asset Manager (EAM)](https://flathub.org/apps/details/io.github.achetagames.epic_asset_manager) for downloading Assets/Plugins from the Marketplace. 

EAM also automates the extraction of older Engine Versions from Epic Docker Images.


### Bridge Plugin ignoring special character inputs
If you are unable to login due to special characters in username/password use a Virtual Keyboard or US keyboard layout

## Troubleshooting
### regenerating project files
`<PATH TO UE>/GenerateProjectFiles.sh -Game <PATH TO PROJECTS>/<ProjectName>/<ProjectName>.uproject`

### building the project for editor (also fixes: Missing Modules error)
`<PATH TO UE>/Engine/Build/BatchFiles/Linux/Build.sh Linux Development -Project=<PATH TO PROJECTS>/<ProjectName>/<ProjectName>.uproject -TargetType=Editor`

### building a specific plugin
`<PATH TO UE>/Engine/Build/BatchFiles/RunUAT.sh BuildPlugin -Plugin=<path to .uplugin> -Package=<output path for compiled plugin>`

### compiling all blueprints
`<PATH TO UE>/Engine/Binaries/Linux/UE4Editor-Cmd <PATH TO PROJECTS>/<ProjectName>/<ProjectName>.uproject -run=CompileAllBlueprints`

### Crash reporter
in `~/.config/Epic/Epic Games/KeyValueStore.ini` add 
```
[Unreal Engine/Identifiers]
AccountId=<your account uuid>
```
the AccountId can be found at the top of the account settings at [epicgames.com](https://www.epicgames.com)


### Unreal Editor Loading/Startup time optimization
glibc version 2.35 is now available on most linux distributions by default and the issue shouldn't affect those anymore.

for older distributions/glibc versions there are patches available which improve the loading time of the unreal editor significantly
[source patches](https://patchwork.sourceware.org/project/glibc/list/?q=17645&archive=both&state=*) note that there is 1/2 and 2/2 parts.
[Ubuntu PPA ](https://launchpad.net/~slonopotamus/+archive/ubuntu/glibc-dso)


### Arabic /Tamil font issue 
missing system fonts may cause all editor dialogues showing up with Tamil/Arabic characters, installing the necessary font packages fixes the issue.

Arch: install `xorg-fonts-misc` and it's dependencies

Debian/Ubuntu: install `xorg-x11-fonts` and `xorg-x11-fonts-misc`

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

as an alternative you can use a relative path to associate your project with a specific engine installation:
![](https://github.com/UnrealEngineLinux/Docs/blob/main/Images/EngineAssociationByRelativePath.png?raw=true)




# Debugging 
`.sym` file is for callstacks
`.debug` files are used when you want to actually attach a debugger to the server


# other

[Integrating third-party libraries as Unreal Engine plugins](https://pgaleone.eu/2023/06/18/unreal-engine-third-party-linux-sysroot-dependencies/)


***


```
This wiki serves as troubleshooting helper for users of Unreal Engine / UEFN, and is not associated with Epic Games.

Epic, Epic Games, the Epic Games logo, Fortnite, the Fortnite logo, Unreal, Unreal Engine, the Unreal Engine logo, Unreal Tournament, 
and the Unreal Tournament logo are trademarks or registered trademarks of Epic Games, Inc. in the United States of America and elsewhere. 

Other brands or product names are the trademarks of their respective owners.
```