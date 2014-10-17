### Download Unity
The latest version is always available from http://unity3d.com/download. Any version of Unity past 4.3.x should work. Unity is closed source, but free to use. 

### Create a New Project
When you launch Unity, it loads a demo project by default. To start with Arcadia, create a new project.

![](http://cl.ly/XxhP/.png)

Enter the name of a new folder you want to store your project in. I am using `/Users/nasser/NewClojureProject`

![](http://cl.ly/Xxcc/.png)

### Download Arcadia
*We are working to get Arcadia into the Unity Asset Store to make this process smoother. Not there yet.*

Grab [our zip file](https://github.com/arcadia-unity/arcadia/archive/develop.zip) and extract it into a folder named `Arcadia` in your Assets folder.  Mine is at `/Users/nasser/NewClojureProject/Assets`, so it looks like this.

![](http://cl.ly/Xxc8/.png)

### Compile
When you tab back into Unity, it will take a moment to import the new assets.

![](http://cl.ly/XxP5/.png)

If you see "Starting REPL..." in the lower left hand corner of your screen, you're all set!

### Writing Clojure Code
All of your Clojure code goes into the `Arcadia/Scripts` folder. Standard Clojure folder naming practices apply, meaning your folder structure should reflect your namespaces. In order to interact with Unity at runtime, you need to define [components](components).