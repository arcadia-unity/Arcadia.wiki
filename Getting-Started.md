These steps will guide you through the procedure of creating a new Unity project with Arcadia enabled. If you've never downloaded Arcadia before, this guide is for you.

Getting started with Arcadia involves three steps:

1. [Start a Unity project](#unity-projects)
2. [Configure Unity to work with Arcadia](#unity-configuration)
3. [Clone the Arcadia repository into project](#cloning-arcadia)

### Unity Projects

_These steps are not Arcadia specific._

Arcadia is installed on a per-project basis. It is developed and tested Unity against 2018.1.x

Launch Unity and select _NEW_ to start a new project

![](http://imgur.com/K89L5Z0.png)

Fill out the _Project name_ and _Location_ fields. These determine where on your hard drive the files associated with the project will be created: a subdirectory with named _Project name_ in the folder _Location_. In the following example, the project files will be created in `/Users/nasser/Projects/ArcadiaDocumentation`.

![](http://imgur.com/zxMnABM.png)

Unity creates four folders to manage each project: Temp, Assets, Library, ProjectSettings. The folder that contains these four folders is the project itself. All of your own game assets (e.g. code, sound files, images, and 3D models) go in Assets. Everything else is essentially Unity's business. When version controlling a Unity project do not commit Temp or Library as their contents are often changed by Unity.

![](http://imgur.com/7VY15sZ.png)

You now have a new Unity project, almost ready for Arcadia.

### Unity Configuration

_We are trying to automate this step, and it may disappear in the future_

By default, Unity is configured in a way that does not allow Arcadia to run well.

#### Mono Runtime

Unity uses an older version of .NET by default that they call "3.5 Equivalent" which prevents any Clojure code from running. To change this to the more current "4.x Equivalent", select from the main menu Edit → Project Settings → Player. This will open the Player inspector in your inspector tab. In the Player inspector, locate Other Settings → Configuration → Scripting Runtime Version and set that to ".NET 4.x Equivalent"

![](https://i.imgur.com/znhOWEz.png)

#### Running in the Background

Unity will stop executing code if its application does not have focus. This is an optimization that gets in the way of live coding, where having Unity in the background while you send code to it from your editor is typical. To change this, in the Player inspector locate Resolution and Presentation → Run in Background and make sure the box is checked.

![](http://imgur.com/XmjGkAe.png)

Unity is now ready for Arcadia.

### Cloning Arcadia

As Arcadia has not been released, the only way to use it at the moment is by cloning the git repository. In the future, Arcadia builds will be available from the Unity Asset store, but the repository cloning path will remain useful for developers who need the most bleeding edge features and fixes.

Git clients work differently, but the basic task is to

1. Clone the Arcadia repository at `https://github.com/arcadia-unity/Arcadia.git` into a folder called Arcadia in your Assets folder
2. Switch to the `develop` branch

On OSX/Linux machine, the shell commands are

```
$ cd ~/Projects/ArcadiaDocumentation/Assets
$ git clone https://github.com/arcadia-unity/Arcadia.git
$ cd Arcadia/
$ git checkout develop
```

On Windows or using a GUI git client you will have to perform the equivalent operations.

Switch back into Unity. It is normal for it to take a moment to load all the new code.

![](http://imgur.com/CdH3qMi.png)

To confirm Arcadia's installation, check your Unity console. If it is not open, select from the main menu Window → Console. There may be errors and warnings, but if it ends with `Starting REPL` and `Arcadia Started!` you should be set.

![](http://imgur.com/PrWoc0P.png)

### Next Steps

Once Arcadia is up and running in your Unity project what's left is to [start live coding by connecting to the Arcadia REPL](https://github.com/arcadia-unity/Arcadia/wiki/REPL) and [develop your game in Clojure](https://github.com/arcadia-unity/Arcadia/wiki/Programming).