### Download Unity
The latest version is always available from http://unity3d.com/download. Any version of Unity past 4.3.x should work. Unity is closed source, but free to use. 

### Create a New Project
When you launch Unity, it loads a demo project by default. To start with Clojure-Unity, create a new project.

![](http://cl.ly/XxhP/.png)

Enter the name of a new folder you want to store your project in. I am using `/Users/nasser/NewClojureProject`

![](http://cl.ly/Xxcc/.png)

### Download Clojure-Unity
*We are working to get clojure-unity into the Unity Asset Store to make this process smoother. Not there yet.*

Grab [our zip file](https://github.com/clojure-unity/clojure-unity/archive/develop.zip) and extract it. The `Assets/Clojure` folder contains the relevant files.

![](http://cl.ly/XxY4/.png)

Copy this folder into your unity project's `Assets` folder. Mine is at `/Users/nasser/NewClojureProject/Assets`, so it looks like this.

![](http://cl.ly/Xxc8/.png)

### Compile
When you tab back into Unity, it will take a moment to import the new assets.

![](http://cl.ly/XxP5/.png)

If you see "Starting UDP REPL..." in the lower left hand corner of your screen, you're all set!

### REPL
Our REPL client can be found at Extra/REPL/SublimeText/client.rb. You can use it from the terminal, or interface it with anything that supports standard input and output.

We also have prebuilt support for [SublimeText](https://github.com/clojure-unity/repl-sublimetext).