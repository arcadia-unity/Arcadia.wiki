# Arcadia

Functional video game development using Clojure in Unity 3D

# Documentation

## Overview
Arcadia is the result of fusing two large, opinionated pieces of software. The result is a system with a quite a few moving parts.

* [Architecture and Vocabulary](architecture) – what everything is and how it fits together
* [Caveats](caveats) – known issues that might violate some assumptions

## The REPL
A simple interactive prompt is exposed as soon as Arcadia is added to your project. nREPL support is not finished.

* [Design](repl/design) – how our REPL works
* [Sublime Text](repl/sublime) – sublime text integration
* [Emacs](repl/emacs) – Emacs integration

## Interop
Clojure's support for accessing host (C#) methods and types is so good that a lot of Arcadia relies on plain interop.

* [Arcadia Interop](interop) – how interop works in Arcadia
* [Clojure JVM Interop](http://clojure.org/java_interop) – explains the basic Clojure syntax
* [Clojure CLR Interop](https://github.com/richhickey/clojure-clr/wiki/CLR-Interop) – explaind CLR interop specifics 


## Unity Library
Arcadia provides a `unity` library that exposes useful features of the Unity engine as idomatic Clojure functions and macros.

* [`unity.core`](unity.core) – basic functionality
* [`unity.hydrate`](unity.hydrate) – conversions beween Clojure's persistent data structures and Unity's scene graph
* [`unity.components`](unity.components) – toosl to write Unity components in pure Clojure

# Gallery

People are already making things in Arcadia!

