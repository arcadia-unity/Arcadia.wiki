### Improving Startup Times

Arcadia's startup time can be improved by clicking `Arcadia → Compiler → AOT Compile Internal Namespaces` menu item. You only need to do this once per project, and each time you update Arcadia from git.

This will compile all of Arcadia's internal namespaces (including Clojure's standard library) into `.clj.dll` files (containing MSIL bytecode) ahead of time. These files can be loaded faster than the `.clj` source code files we currently ship. Otherwise, internal namespaces are compiled every time [the VM is restarted](#vm-restarting), which can slow down your workflow considerably.

### Using MAGIC
The [MAGIC project](https://github.com/nasser/magic) is a Clojure compiler library for the CLR. In some situations, it can generate faster bytecode than standard ClojureCLR, but it is not as complete. Specifically, it tends to do a better job of handling value types and reducing needless allocation.

#### Installation

Add `[nasser/magic "0.0.1-SNAPSHOT"]` to the `:dependencies` in your configuration file.

#### Usage
MAGIC's public facing API is in the `magic.api` namespace.

```clj
(ns foo
  (:require [magic.api :as m]))
```

At the moment, MAGIC exposes two macros: `defn` and `faster`.

### `defn`
`magic.api/defn` is meant to be a drop in replacement for `clojure.core/defn`. It compiles the function in MAGIC, then creates a Clojure var in the namespace referring to that new function. That var is then invokeable from standard Clojure functions as well as MAGIC compiled functions. Note that invoking a MAGIC-complied function from Clojure code will not be able to preserve type information, and any value type arguments will be boxed. Calling MAGIC-compiled function from other MAGIC-compiled functions avoids this.

```
(m/defn pow2 [^float n] (* n n))

(m/defn sum-pow [^float n] (+ (pow2 n) (pow2 n))
```

### `faster`
`magic.api/faster` compiles *arbitrary expressions* in MAGIC. It captures all closed over bindings, so it is useful in situations where you need to use features that MAGIC does not support yet (see below).

```clj
(defn bar [n]
  (m/faster (* n n))

(defn qux [n]
  (let [^long m (map (fn [x] (* x x)) n)] ;; MAGIC cannot do this
    (m/faster (* m m))))                  ;; but it closes over m
```

## Limitations
The [progress file in MAGIC's repo](https://github.com/nasser/magic/blob/master/progress.md) tracks how far along the compiler is, but basically MAGIC is currently unable to do the following:

* Dynamic call sites
* `fn` expressions inside of other functions
* `letfn`
* `case`
* `reify`
* `deftype`