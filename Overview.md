***NOTE** Until our documentation settles down, [USAGE.md](https://github.com/arcadia-unity/Arcadia/blob/develop/USAGE.md) is a better source of up to date information*

Arcadia is the result of fusing two large, opinionated pieces of software. 

### Clojure
[Clojure](http://clojure.org/) is a programming language designed by [Rich Hickey](https://github.com/richhickey) and maintained by the Clojure community. It is a modern [Lisp](http://en.wikipedia.org/wiki/Lisp_(programming_language)), emphasizing functional programming and persistent data structures. It was originally built to target the Java Virtual Machine.

### Unity
[Unity](http://unity3d.com/) is a freely available, industry standard game engine and authoring tool that aims to make game development more manageable. It is scriptable using C#, Boo, or UnityScript, all of which run in a Mono virtual machine, an implementation of Microsoft's Common Language Runtime.

### ClojureCLR
A [separate port](https://github.com/clojure/clojure-clr) of the language targeting Microsoft's Common Language Runtime and Mono has existed for five years and is largely maintained by [David Miller](https://github.com/dmiller).

### Arcadia
The Arcadia project takes ClojureCLR, [introduces some necessary patches](https://github.com/arcadia-unity/clojure-clr/tree/unity), and embeds it into Unity, bringing a powerful modern Lisp into the world of professional game development.