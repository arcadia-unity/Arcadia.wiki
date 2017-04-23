***NOTE** Until our documentation settles down, [USAGE.md](https://github.com/arcadia-unity/Arcadia/blob/develop/USAGE.md) is a better source of up to date information*

Getting started with Arcadia involves:

1. [Starting a Unity project](#unity-projects)
2. [Configuring Unity to work with Arcadia](#unity-configuration)
3. [Cloning Arcadia repository into project](#cloning-arcadia)
4. [Connecting to the REPL](#livecoding-and-the-repl)

Building and exporting games are covered in other sections of the wiki.

## Unity Projects
*These steps are not Arcadia specific.*

Arcadia is installed on a per-project basis. It is primarily developed and tested on OSX with Unity 5.4.x.

Launch Unity and select *NEW* to start a new project

![](http://imgur.com/K89L5Z0.png)

Fill out the *Project name* and *Location* fields. These determine where on your hard drive the files associated with the project will be created: a subdirectory with named *Project name* in the folder *Location*. In the following example, the project files will be created in `/Users/nasser/Projects/ArcadiaDocumentation`.

![](http://imgur.com/zxMnABM.png)

Unity creates four folders to manage each project: Temp, Assets, Library, ProjectSettings. The folder that contains these four folders is the project itself. All of your own game assets (e.g. code, sound files, images, and 3D models) go in Assets. Everything else is essentially Unity's business. When version controlling a Unity project do not commit Temp or Library as their contents are often changed by Unity.

![](http://imgur.com/7VY15sZ.png)

You now have a new Unity project, almost ready for Arcadia.

## Unity Configuration
*We are trying to automate this step, and it may disappear in the future*

By default, Unity is configured in a way that does not allow Arcadia to run well.

### Mono Runtime
Unity uses a subset of the .NET 2.0 framework by default, which prevents any Clojure code from running. To change this to the full framework, select from the main menu Edit → Project Settings → Player. This will open the Player inspector in your inspector tab. In the Player inspector, locate Other Settings → Optimization → Api Compatibility Level and set that to .NET 2.0

![](http://imgur.com/ixba13Y.png)

### Running in the Background
Unity will stop executing code if its application does not have focus. This is an optimization that gets in the way of live coding, where having Unity in the background while you send code to it from your editor is typical. To change this, in the Player inspector locate Resolution and Presentation → Run in Background and make sure the box is checked.

![](http://imgur.com/XmjGkAe.png)

Unity is now ready for Arcadia.

## Cloning Arcadia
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

## Livecoding and the REPL
One of Arcadia's most exciting features is it's ability to livecode Unity. This is enabled by Clojure which, as a member of the Lisp family of programming languages, is designed with a Read Evaluate Print Loop (or REPL) in mind. The function of a REPL is to

1. **Read incoming source code**, turning text into expressions
2. **Evaluate new expressions**, producing values, creating new functions, or effecting the state of the application
3. **Print the results** back to the programmer
4. **Loop** back to the first step, waiting for more code

The evaluated code can be as large as a whole file, or as small as an individual expression. The REPL is used to incrementally sculpt your game while developing it, to query the state of things while debugging, to put on livecoding performances, and much more. 

### Under the Hood
Arcadia uses a custom UDP socket REPL listening on port 11211. *It does not use nREPL*, though it may move to the built in Clojure socket REPL at some point in the future.

The current protocol aims to be straightforward:

1. The REPL runs inside of Unity on a separate thread
2. It expects strings of valid Clojure code over UDP on port 11211
3. When new code is received, it is placed in a queue
4. Meanwhile, on a regular interval, the contents of the queue are evaluated on the *main thread*
5. The results of the evaluation are sent back over the socket

### Editor Integration
Arcadia becomes most powerful when you can integrate the REPL into your coding editor. This is an area we are actively working on and has not settled down completely. We currently have a number of solutions, and you find what works best for you, your workflow, your editor, and your OS.

#### Command Line
Our included REPL client is `Infrastructure/Repl.exe`. It is written in C#, maintained in its [own repository](https://github.com/arcadia-unity/Repl.exe), and designed to run on Mono and .NET. The associated `Infrastructure/repl` shell script will locate Unity's Mono VM on your system and launch `Repl.exe` using it. OSX and Linux users should use the shell script, and Windows users should be able to launch `Repl.exe` like any other .NET binary.

`Repl.exe` eliminates the dependency on external scripting languages (past REPL clients were written in Ruby and JavaScript) and uses Clojure's reader to check for balanced forms, making it more robust.

#### Emacs
[Emacs support](https://github.com/arcadia-unity/arcadia-dot-el) uses the included Ruby and Node REPL clients.

#### SumblimeText
Our [current SumblimeText support](https://github.com/arcadia-unity/repl-sublimetext) builds on [SublimeREPL](http://sublimerepl.readthedocs.io/en/latest/), which you will have to install first. It uses copies of the Ruby and Node REPL clients.

Work has started on an [alternative SumblimeText REPL integration](https://github.com/nasser/pipe) that does not depend on the script clients.

## hello world

Once you have a repl you're ready to start interacting with Unity's scenegraph.  Enter play mode and try the following commands:

```clj
(use 'arcadia.core)
(log "hello")
(create-primitive :cube)
(destroy (object-named "Cube")
```