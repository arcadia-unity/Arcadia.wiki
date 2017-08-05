## Cloning MAGIC & dependencies
Clone the following repos into `Assets`:

* https://github.com/nasser/magic
* https://github.com/nasser/mage
* https://github.com/clojure/tools.analyzer

You'll need to let Arcadia know about their source paths, which can be done in a `configuration.edn` file placed in `Assets`:

```clj
{ :arcadia.compiler/loadpaths [
    "Assets/magic"
    "Assets/mage"
    "Assets/tools.analyzer/src"]}
```

## Usage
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