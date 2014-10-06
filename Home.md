# Arcadia

Clojure in Unity 3D

# Documentation

## Overview
Arcadia is the result of fusing two large, opinionated pieces of software. The result is a system 

## The REPL
A simple interactive prompt is exposed as soon as Arcadia is added to your project.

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