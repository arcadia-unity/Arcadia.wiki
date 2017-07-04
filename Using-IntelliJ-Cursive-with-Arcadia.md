# GETTING AUTOCOMPLETE WORKING

### GIVEN...

***

* IntelliJ and Cursive Are installed
   - https://www.jetbrains.com/idea/
   - https://cursive-ide.com/
* Unity is installed and you have set up the project according to the Usage guide.  You now have an Assets folder with Arcadia in it.
   - For demonstration purposes, I have named my project CursiveArcadia in the examples that follow
### WHEN...
***
1. In IntelliJ, File > Open... Select your Unity Project
![Select your project's containing folder](http://i.imgur.com/RL2NkpU.jpg)
2. In the Project Panel on the left, select the Assets directory
![assets directory](http://i.imgur.com/S9aOAiw.png)
3. Right click, mark the directory as Sources Root
![Mark as sources Root](http://i.imgur.com/undefined.png)
4. Create a new Clojure Namespace within the Assets directory, name it anything you want.
![new namespace](http://i.imgur.com/GQ947H8.png)
5. At the top, you'll get a warning that no Project SDK is defined.  Click the suggested link, and choose the default IDE jdk (unless you have some other jdk you would prefer)
![setup sdk](http://i.imgur.com/IC7Kn5e.png)
![default IDE SDK](http://i.imgur.com/JYbrH1t.png)

### THEN...
***
1. To get IntelliSense running against your project and its dependencies, refresh your leiningen projects (double tapping shift and searching for `Refresh Leiningen Projects`) or restart Intellij.  You will need to do this again whenever you add new external clojure files to the project.
![refresh projects](http://i.imgur.com/C3Ecq5f.png)
2. See the magic at work!  In your clojure code, require the arcadia project and you should see intelliJ suggest autocompletion options for you.
![require arcadia](http://i.imgur.com/ekXU4IE.png)
![function autocomplete](http://i.imgur.com/vHBMIYZ.png)


# GETTING THE REPL WORKING

### GIVEN...
***
* You have completed the steps above
   - Specifically, you need to have an intelliJ project that contains the Assets directory of your Unity Project.

### WHEN...
***
1. Clone the [The Arcadia nREPL project](https://github.com/spacepluk/arcadia.nrepl) into your Assets folder and, per the docs, place a .nrepl-port file into the project directory:
```
cd path/to/your/unity/project/Assets
git clone git@github.com:spacepluk/arcadia.nrepl.git
echo 7888 > arcadia.nrepl/.nrepl-port
```
2. 