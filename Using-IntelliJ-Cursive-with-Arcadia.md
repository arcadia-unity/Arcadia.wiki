_An example project to get started, if anyone has any feedback for improvements please create an issue!: https://github.com/Folcon/arcadia-example-project_

### GETTING AUTOCOMPLETE WORKING

#### GIVEN...
***

* IntelliJ and Cursive are installed
   - https://www.jetbrains.com/idea/
   - https://cursive-ide.com/
* Unity is installed and you have set up the project according to the Usage guide.  You now have an Assets folder with Arcadia in it.
   - For demonstration purposes, I have named my project CursiveArcadia in the examples that follow

#### WHEN...
***
1. In IntelliJ, File > Open... Select your Unity Project
![Select your project's containing folder](http://i.imgur.com/RL2NkpU.jpg)
2. In the Project Panel on the left, select the Assets directory
![assets directory](http://i.imgur.com/S9aOAiw.png)
3. Right click, mark the directory as Sources Root
![Mark as sources Root](http://i.imgur.com/WI7OSzm.png)
4. Create a new Clojure Namespace within the Assets directory, name it anything you want.
![new namespace](http://i.imgur.com/GQ947H8.png)
5. At the top, you'll get a warning that no Project SDK is defined.  Click the suggested link, and choose the default IDE jdk (unless you have some other jdk you would prefer)
![setup sdk](http://i.imgur.com/IC7Kn5e.png)
![default IDE SDK](http://i.imgur.com/JYbrH1t.png)

#### THEN...
***
* To get autocompletion running against your project and its dependencies, refresh your leiningen projects (double tapping shift and searching for `Refresh Leiningen Projects`) or restart Intellij.  You will need to do this again whenever you add new external clojure files to the project.
![refresh projects](http://i.imgur.com/C3Ecq5f.png)
* See the magic at work!  In your Clojure code, require the Arcadia project and you should see IntelliJ suggest autocompletion options for you.
![require arcadia](http://i.imgur.com/ekXU4IE.png)
![function autocomplete](http://i.imgur.com/vHBMIYZ.png)


### GETTING THE REPL WORKING

#### GIVEN...
***
* You have completed the steps above
   - Specifically, you need to have an IntelliJ project that contains the Assets directory of your Unity Project.

#### WHEN...
***
1. Clone the [The Arcadia nREPL project](https://github.com/spacepluk/arcadia.nrepl) into your Assets folder and, per the docs, place a .nrepl-port file into the project directory:
```shell
$ cd path/to/your/unity/project/Assets
$ git clone git@github.com:spacepluk/arcadia.nrepl.git
$ echo 7888 > arcadia.nrepl/.nrepl-port
```
2. In your IntelliJ project Panel, navigate to the project.clj of the newly cloned project and right click.  Select "Add as Leiningen Project"
![add leiningger project](http://i.imgur.com/0BYths4.png)
3. You'll need to create 2 new run configurations.  One to start the nREPL bridge, and one to connect to it.  In the toolbar, select Edit Configurations (if your toolbar isn't displayed, just google how to edit run configurations in IntelliJ)
![edit configurations](http://i.imgur.com/ATxR4Fq.png)
4. Create your first run configuration.  Select the Leiningen configuration from the drop down, ensure the settings match up with the picture shown below, and click "apply" before proceeding to the next step:
![select leiningen run config](http://i.imgur.com/gHl9LKk.png)
![name it, set arguments to "run"](http://i.imgur.com/jRfPEHw.png)
5. Create your second run configuration.  Select the Clojure REPL > Remote configuration from the drop down,  ensure the settings match up with the picture shown below, and click "apply"
![remote clojure repl](http://i.imgur.com/s1tWpuZ.png)
![set to localhost on port 7888](http://i.imgur.com/e11aJGv.png)

#### THEN...
***
* With your Unity project open, run the Start Arcadia REPL configuration, wait for it to start up, and then run your Connect to Arcadia REPL config.
* You'll see the terminal output showing the nREPL bridge starting up (mine shows some kind of irrelevant error), and you'll see the REPL window appear on the left.  Evaluate the arcadia require statement, then eval a log statement and see it show up in the Unity console!
![eval log statement with repl running](http://i.imgur.com/NFJA1TH.png)
![observe output in repl window](http://i.imgur.com/TNwKJe0.jpg)
![success!](http://i.imgur.com/er11mIo.png)