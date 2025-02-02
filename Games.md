# DXVK launch parameters "NVIDIA"
- __GL_SHADER_DISK_CACHE=1 __GL_SHADER_DISK_CACHE_SKIP_CLEANUP=1 DXVK_HUD=compiler mangohud gamemoderun %command%

## Wakfu/Dofus/Ankama Games
- [ankama-launcher](https://aur.archlinux.org/pkgbase/ankama-launcher) ```auracle```

## Minecraft Official
- [minecraft-launcher](https://aur.archlinux.org/pkgbase/minecraft-launcher) ```auracle```

## Minecraft Unofficial
- [SKLauncher](https://skmedix.pl/downloads)
- [jre-openjdk](https://archlinux.org/packages/?name=jre-openjdk)
> Create a bash script
````
#!/bin/sh
java -jar SKlauncher.jar --workDir /path/to/
````

## League of Legends

### Dependencies
- lib32-unixodbc ``auracle``
- sudo pacman -S winetricks bash curl openssl samba mesa-utils gnutls lib32-gnutls libldap lib32-libldap openal lib32-openal libpulse lib32-libpulse alsa-lib lib32-alsa-lib mpg123 lib32-mpg123 unixodbc vkd3d lib32-vkd3d vulkan-icd-loader lib32-vulkan-icd-loader
- > Also download the graphics card drivers

### League of Legends
- wine-lol ``auracle``
> [wine-lol already compiled](https://drive.google.com/file/d/1zQSkOfyMIpC0RSiJoUhv5vPrDSH-X2C0/view?usp=sharing)

### Script helper
- leagueoflegends-git ``auracle``

### Installing
- leagueoflegends install

- > do not log in while installing
- > exit the window when the game installation is finished
- leagueoflegends start

### Reference

https://github.com/kyechou/leagueoflegends

## Vintage Story Modding
### Dependencies
> Download the sdk
- sudo pacman -S dotnet-sdk-7.0
> Download cake for building the mod
- dotnet tool install Cake.Tool --global

### IDE
- code
> Enable extensions: [C#](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp)
> If you are getting errors consider downloading ``sudo pacman -S dotnet-runtime``

> Enable global path for vintage story
- vim ~/.bashrc

``Add``
```
export VINTAGE_STORY="/home/user/..." <-- path to vintage story
```
> Consider rebooting the system after that

> Download mod template
- dotnet new install VintageStory.Mod.Templates
> Creating a mod template
- dotnet new vsmod --AddSolutionFile -o modname
> Creating a dll only template
- dotnet new vsmoddll --AddSolutionFile -o mytestmod
### Options
--IncludeVSSurvivalMod --> Include survival mod dependency

### Issues
> Vintagestory.API.Common not found
- The VINTAGE_STORY variable is not set, consider setting in .bashrc and rebotting the system, or you can manually change it in csproj for you mod folder ``modname/modname.csproj`` --> ``<Reference Include="VintageStoryAPI">...`` also change in ``CakeBuild/CakeBuild.csproj``
> Unable to find package Microsoft.NETCore.App.Host.arch-x64
- dotnet add package [Microsoft.NETCore.App.Host.linux-x64](https://www.nuget.org/packages/Microsoft.NETCore.App.Host.linux-x64)

``Add this to csproj in CakeBuild and modname csproj``
```xaml
<PropertyGroup>
  <RuntimeIdentifier>linux-x64</RuntimeIdentifier>
</PropertyGroup>
```

### Building Option 1
![image](https://github.com/LeandroTheDev/arch_linux/assets/106118473/4df2ebf8-d705-4342-be8c-85ebee4bcd2e)

![image](https://github.com/LeandroTheDev/arch_linux/assets/106118473/d0d867b3-0f88-4676-893e-31fad70ffdde)

![image](https://github.com/LeandroTheDev/arch_linux/assets/106118473/31eafa9a-b5e8-4a5b-979a-f29e99753312)

> Sometimes will not create the task to run, if not add this to the .vscode/tasks.json
```json
{
  "label": "run",
  "command": "dotnet",
  "type": "process",
  "args": [
    "run",
    "--project",
    "${workspaceFolder}/CakeBuild/CakeBuild.csproj"
  ],
  "problemMatcher": "$msCompile"
},
```

### Building Option 2
- chmod +x build.sh
- ./build.sh