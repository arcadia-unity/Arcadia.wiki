These steps will guide you through the procedure of creating a new Unity project with Arcadia enabled. If you've never downloaded Arcadia before, this guide is for you.

Getting started with Arcadia involves three steps:

1. [Start a Unity project](#start-unity-project)
2. [Configure Unity to work with Arcadia](#unity-configuration)
3. [Clone the Arcadia repository into project](#cloning-arcadia)

### Start Unity Project

Create a new Unity project [as you normally would](https://docs.unity3d.com/Manual/GettingStarted.html).

### Mono Runtime Configuration

There are three settings under Edit → Project Settings → Player that need to be set so that Arcadia runs in the proper Mono environment:

* Scripting Runtime: .NET 4.x Equivalent
* Scripting Backend: Mono
* Api Compatibility Level: .NET 4.x

This varies a bit between versions of Unity, but generally these settings are found in the Player inspector under Other Settings → Configuration. The final inspector should look something like this:

![](https://i.imgur.com/4dtLPFK.png)

You may be asked to restart Unity. This is normal, let Unity do its thing.

### Cloning Arcadia

The only way to use it at the moment is by cloning the git repository. In the future, Arcadia builds will be available from the Unity Asset store, but the repository cloning path will remain useful for developers who need the most bleeding edge features and fixes.

Git clients work differently, but the basic task is to clone the Arcadia repository at `https://github.com/arcadia-unity/Arcadia.git` into a folder called "Arcadia" in the Assets folder of your Unity project.

On OSX/Linux machine, the shell commands are

```
$ cd /path/to/unity/project/Assets
$ git clone https://github.com/arcadia-unity/Arcadia.git
```

On Windows or using a GUI git client you will have to perform the equivalent operations.

Switch back into Unity. It is normal for it to take a moment to load all the new code.

![](http://imgur.com/CdH3qMi.png)

To confirm Arcadia's installation, check your Unity console. If it is not open, select from the main menu Window → Console. There may be errors and warnings, but if it ends with `Starting REPL` and `Arcadia Started!` you should be set.

![](http://imgur.com/PrWoc0P.png)

### First Compile

From the main menu select Arcadia → AOT Compile to compile all of Arcadia's source code into your project. This will ensure optimal load times.

### Next Steps

Once Arcadia is up and running in your Unity project what's left is to [start live coding by connecting to the Arcadia REPL](https://github.com/arcadia-unity/Arcadia/wiki/REPL) and [develop your game in Clojure](https://github.com/arcadia-unity/Arcadia/wiki/Programming).